A continuación tienes la resolución completa, **paso a paso y explicando el razonamiento detrás de cada decisión**, del parcial integrador **Campus 360**. Está estructurada exactamente como deberías responderlo en un examen profesional o defensa arquitectónica, integrando los conceptos del material teórico y las buenas prácticas de **AWS**.

---

# Paso 0: Lectura Estratégica del Caso (Extraer Drivers y Restricciones)

Antes de responder una sola línea o dibujar un diagrama, en arquitectura siempre se extraen del enunciado tres cosas: **qué debe hacer (funcional)**, **qué tan bien debe hacerlo (atributos de calidad)** y **qué límites nos atan las manos (restricciones)**.

1. **Objetivos funcionales:**
   * Plataforma web y móvil (**Campus 360**): consultar materias, horarios, calificaciones y cupos; registrar inscripciones; generar reportes administrativos.
   * Procesamiento diario de registros académicos (transformaciones sucesivas).
   * Posible módulo futuro/evaluado de recomendaciones académicas.
2. **Atributos de calidad cuantificados (Drivers):**
   * **Rendimiento / Escalabilidad:** Soportar hasta **4.000 usuarios concurrentes**; **p95 < 800 ms** en consultas.
   * **Disponibilidad:** Objetivo del **99,95 %** durante períodos de inscripción ($\le 21,6\text{ min}$ de caída mensual).
   * **Consistencia / Integridad:** Cero inscripciones duplicadas y cero sobrecupo.
   * **Disponibilidad offline / Usabilidad:** App móvil debe consultar información previamente sincronizada **sin conexión**.
   * **Seguridad:** Proteger datos personales y académicos (PII).
   * **Resiliencia / Tolerancia a fallas externas:** Convivir con un sistema académico heredado con fallas intermitentes.
3. **Restricciones del proyecto (Crucial para no sobre-ingenierizar):**
   * **10 semanas** de ejecución.
   * **Presupuesto limitado.**
   * **Equipo reducido.**

> **Regla de oro de examen:** Si propones una arquitectura de 12 microservicios con Kafka y Kubernetes teniendo **10 semanas, presupuesto limitado y un equipo reducido**, estás desaprobando por *ignorar el contexto* y crear *complejidad accidental*. La solución debe ser **simple, sólida, modular y cloud-pragmática**.

---

# CONSIGNA 1: Análisis y Diseño de la Solución Arquitectónica

## 1.1 Análisis crítico de la arquitectura preliminar

El equipo de desarrollo afirma: *"nuestra arquitectura es suficiente porque permite implementar todas las funcionalidades requeridas"*.
**Por qué ese argumento es erróneo:** Están evaluando únicamente la **funcionalidad** (qué hace), ignorando por completo los **atributos de calidad** ($\text{Sistema} = \text{Funcionalidad} + \text{Calidad}$). Dos sistemas pueden hacer las mismas funciones, pero uno colapsar en producción el primer día de inscripción.

### Diferenciación entre problemas funcionales y de atributos de calidad

* **Aspectos funcionales (Cubiertos en lo básico, con huecos):**
  * La propuesta inicial (EC2 + DynamoDB + S3 + Lambda) permite programar las pantallas y endpoints para consultar materias, inscribir y generar reportes.
  * *Huecos funcionales omitidos:* No contempla la **consulta offline móvil** ni el diseño del **procesamiento diario** ni la integración explícita con el **sistema heredado**.

* **Problemas vinculados con Atributos de Calidad (Riesgos críticos):**

| Atributo | Decisión inicial / Omisión | Riesgo y consecuencia en operación real |
| :--- | :--- | :--- |
| **Disponibilidad** | **Única instancia de EC2**, sin redundancia ni balanceador; sin estrategia de recuperación; dependencia directa de un sistema heredado inestable. | **Punto Único de Falla (SPOF):** Si cae la EC2 (falla de hardware, AZ o actualización), cae todo Campus 360. Si el sistema heredado cae durante una inscripción, bloquea en serie las inscripciones. Imposible alcanzar **99,95%**. |
| **Rendimiento y Escalabilidad** | Única instancia EC2 procesando toda la carga + consultas directas repetitivas a BD para materias/horarios. | Ante **4.000 usuarios concurrentes**, se saturan CPU, RAM y conexiones de la instancia única, disparando latencias por encima de los **800 ms** o provocando *timeouts*. No puede escalar horizontalmente. |
| **Consistencia** | **DynamoDB sin control explícito de concurrencia** ni transacciones. | **Condiciones de carrera (*Race Conditions*):** Si queda 1 cupo y 20 estudiantes presionan "Inscribir" en el mismo milisegundo, todos leen `cupos = 1` y todos escriben su inscripción $\implies$ **sobrecupo e inscripciones duplicadas**. |
| **Seguridad** | **S3 con acceso público** + **permisos IAM amplios** + ausencia de cifrado/auditoría documentada. | **Brecha grave de datos (Confidencialidad/Integridad):** Cualquier persona en internet puede listar/descargar documentos o datos personales de estudiantes en S3. Si se compromete la EC2 o Lambda, el atacante tiene permisos de administrador sobre la cuenta AWS. |
| **Mantenibilidad y Observabilidad** | Sin monitoreo, sin logs centralizados ni límites internos definidos. | Ante un error en inscripción (invisibilidad), el equipo no puede diagnosticar si falló la EC2, DynamoDB o el sistema heredado (*MTTR altísimo*). Mezclar reglas de negocio con el legacy generará deuda técnica severa. |

---

## 1.2 Organización arquitectónica propuesta

### Estilo estructural principal: Monolito Modular + Procesamiento Asíncrono Desacoplado
**¿Por qué Monolito Modular y no Microservicios?**
Dadas las restricciones de **10 semanas, equipo reducido y presupuesto limitado**, un enfoque de microservicios introduciría complejidad operacional innecesaria (múltiples repositorios, pipelines, tracing complejo, consistencia distribuida). Un **Monolito Modular** (organizado internamente con **Arquitectura Hexagonal / Puertos y Adaptadores**) ofrece:
1. Un único artefacto desplegable fácil de desarrollar, depurar y mantener por un equipo chico.
2. **Transacciones ACID locales** directas para garantizar cero sobrecupo.
3. Límites internos estrictos por módulo de dominio (`Catálogo`, `Inscripciones`, `Cupos`, `Calificaciones`, `Integración Legacy`, `Recomendaciones`), permitiendo extraer un módulo a microservicio en el futuro si llegara a ser necesario.

### Distribución de responsabilidades, comunicación, persistencia y circulación de datos
1. **Capa de Entrada y Entrega de Contenido:**
   * **CloudFront + S3 (Frontend Web):** Sirve los archivos estáticos de la web (SPA) desde el borde con latencia mínima.
   * **API Gateway / Application Load Balancer (ALB):** Recibe el tráfico HTTPS (web y móvil), aplica *rate limiting* (AWS WAF), valida tokens JWT (**Amazon Cognito**) y balancea la carga entre múltiples instancias del backend.
2. **Núcleo Transaccional (Backend en EC2 Auto Scaling Multi-AZ):**
   * **Módulo de Catálogo y Consultas (Lectura intensiva):** Usa patrón **Cache-Aside con Amazon ElastiCache (Redis)**. Las consultas de materias, horarios y cupos disponibles golpean primero a Redis (respuestas en $<10\text{ ms}$, garantizando cómodamente el **p95 < 800 ms** para 4.000 usuarios).
   * **Módulo de Inscripciones y Cupos (Escritura crítica):** Opera con **Amazon RDS PostgreSQL (Multi-AZ)** utilizando transacciones ACID, restricciones de unicidad (`UNIQUE(estudiante_id, comision_id)`) para impedir duplicados y actualización atómica condicional (`UPDATE comisiones SET cupo_disponible = cupo_disponible - 1 WHERE id = ? AND cupo_disponible > 0`) para impedir sobrecupo bajo concurrencia extrema.
   * **Módulo de Integración Legacy (Anti-Corruption Layer - ACL):** Aísla al dominio de las fallas e inconsistencias del sistema heredado. Mantiene una réplica/caché local de datos académicos maestros y utiliza **Amazon SQS (+ Dead-Letter Queue)** con **Circuit Breaker, Timeouts y Reintentos con Exponential Backoff** para sincronizar novedades hacia el sistema heredado sin bloquear al estudiante.
3. **Procesamiento Asíncrono (Reportes y Tareas Pesadas):**
   * Cuando un administrativo pide un reporte, el backend encola un mensaje en **Amazon SQS**. **AWS Lambda** consume la cola, consulta una **Réplica de Lectura de RDS** (para no impactar la BD transaccional de inscripciones), genera el archivo y lo guarda en **S3 Privado**, entregando al usuario una **Pre-signed URL** temporal.
4. **Aplicación Móvil (Offline-First):**
   * Implementa el patrón **Repository local** usando **SQLite** en el dispositivo. Al tener red, sincroniza deltas (materias, horarios, historial, comprobantes) vía API (`Last-Modified` / `ETag`); sin conexión, consulta directamente la base SQLite local.

---

## 1.3 Aplicabilidad de los estilos: Data Flow, Pipe & Filters, Repository y Blackboard

Analizamos cada uno de los cuatro estilos aplicados a los distintos procesos de **Campus 360**:

1. **Data Flow (Variante Batch Sequential) $\implies$ SÍ APLICA (Procesamiento diario de registros).**
   * *Proceso:* *"Procesar diariamente registros académicos mediante sucesivas transformaciones"*.
   * *Justificación:* Es un proceso nocturno o periódico sobre un volumen completo de registros del día (ej. cierre de actas, consolidación de inscripciones y calificaciones) donde cada etapa toma un lote completo, lo transforma y produce un resultado para la siguiente etapa ($R = f_3(f_2(f_1(x)))$).
   * *Implementación en AWS:* Archivos crudos depositados en S3 $\to$ orquestados por **AWS Step Functions** (o AWS Batch / Glue) ejecutando pasos secuenciales hasta generar el consolidado final.
   * *Exclusión:* **No aplica** al flujo interactivo de inscripciones web/móvil porque requiere estado compartido, baja latencia y transacciones de concurrencia.

2. **Pipe & Filters $\implies$ APLICA PARCIALMENTE (como especialización de Data Flow para streams o sanitización modular).**
   * *Justificación:* Como $\text{Pipe \& Filters} \subset \text{Data Flow}$, es muy útil si el procesamiento de registros o importación de archivos del sistema heredado se diseña como **etapas pequeñas, independientes y reutilizables** (ej. `Filtro 1: Leer/Parsear CSV` $\to$ `Filtro 2: Validar formato/tipos` $\to$ `Filtro 3: Normalizar caracteres y legajos` $\to$ `Filtro 4: Enriquecer con plan de estudios`), conectadas por streams o colas SQS sin compartir estado interno.
   * *Cuidado / Restricción:* Si el proceso diario requiere operaciones sobre el conjunto total (como ordenamiento global o cruces complejos de cierre contable), **Batch Sequential** es más natural que un flujo continuo puro de *Pipe & Filters*.

3. **Repository $\implies$ SÍ APLICA (en dos planos: Integración Central y Cliente Móvil).**
   * *Plano 1 (Núcleo del sistema — Fuente Común de Verdad):* Los sistemas previos de la universidad sufrían *inconsistencias de datos*. Organizar los módulos de Campus 360 alrededor de un **almacenamiento central compartido (RDS PostgreSQL + S3)** resuelve el problema convirtiéndolo en la **Fuente Común de Verdad (SSOT)** y desacoplando a los módulos productores de los consumidores (como Reportes).
     * *Mitigación de desventajas del estilo:* Para evitar el **SPOF** del repositorio usamos RDS Multi-AZ; para evitar el **cuello de botella** ante 4.000 usuarios agregamos ElastiCache (Redis) y Réplica de lectura; para mitigar el **acoplamiento al esquema** encapsulamos el acceso detrás de contratos internos y puertos.
   * *Plano 2 (App Móvil Offline):* El patrón **Repository** en el móvil abstrae el origen de datos (`API remota` vs `SQLite local`), cumpliendo el requisito de consulta sin conexión.

4. **Blackboard $\implies$ APLICA CONCEPTUALMENTE al Módulo de Recomendaciones, pero se POSTERGA / ACOTA por restricciones del proyecto.**
   * *Análisis de aplicabilidad:* El enunciado plantea *"un módulo de recomendaciones que combine reglas académicas, correlatividades y conocimiento de distintos especialistas"*. Este problema encaja **exactamente** con el estilo **Blackboard**: no hay un algoritmo secuencial único; distintas *Knowledge Sources (KS)* (`KS_Correlatividades`, `KS_Horarios`, `KS_CargaAcademica`, `KS_ReglasEspeciales`) pueden aportar hipótesis incrementales sobre el estado del estudiante en un pizarrón coordinado por un módulo de *Control*.
   * *Justificación arquitectónica (Trade-off por restricciones):* Blackboard introduce **alta complejidad en el componente de Control, comportamiento no determinístico y testing difícil**. Con **10 semanas, equipo reducido y presupuesto acotado**, construir un Blackboard completo pondría en riesgo la entrega de la funcionalidad crítica (las inscripciones).
   * *Decisión:* Se deja el módulo encapsulado tras una interfaz en el Monolito Modular (para extensibilidad futura); en la **Fase 1 (las 10 semanas)** se implementa con un motor de reglas determinístico acotado, dejando la evolución hacia una arquitectura Blackboard completa para **Fase 2** una vez estabilizadas las inscripciones.

---

## 1.4 Selección y fundamentación de servicios AWS

| Servicio AWS | Decisión | Fundamentación técnica y económica |
| :--- | :--- | :--- |
| **Amazon CloudFront** | **SE USA** | CDN global con baja latencia y bajo costo. Entrega la app web (desde S3) cerca del usuario y cachea respuestas estáticas/públicas, descargando al backend. Integra **AWS WAF** para frenar ataques DDoS/bots en periodos de inscripción. |
| **Amazon S3** | **SE USA (Privado)** | Almacenamiento de archivos adjuntos, estáticos del frontend y reportes PDF/CSV generados. **Corrección crítica:** Se bloquea todo acceso público (*Block Public Access*). El frontend se sirve vía **CloudFront OAC** y los reportes privados mediante **Pre-signed URLs** de corta duración. |
| **Amazon API Gateway** vs **ALB** | **SE USA ALB** *(o API Gateway HTTP API)* | Con backend en EC2 dentro de VPC privada, un **Application Load Balancer (ALB)** es más económico para 4.000 usuarios concurrentes sostenidos que API Gateway REST (que cobra por millón de llamadas) y ofrece *health checks* nativos y enrutamiento directo a instancias EC2 en múltiples AZs. *(Nota: API Gateway HTTP API puede usarse delante si se requieren APIs serverless directas para Lambda/móvil).* |
| **Amazon EC2 (con Auto Scaling Group)** | **SE USA (Multi-AZ)** | En lugar de 1 EC2 fija (SPOF), usamos un **Auto Scaling Group** con al menos **2 instancias EC2 (en 2 AZs distintas)** que escalan horizontalmente ante picos de CPU/red (4.000 usuarios). Mantiene el presupuesto controlado usando instancias medianas escalables solo en ventanas de inscripción. |
| **Amazon DynamoDB** vs **RDS PostgreSQL** | **SE REEMPLAZA por RDS PostgreSQL Multi-AZ** *(DynamoDB opcional para sesiones/idempotencia)* | **Justificación clave (Trade-off):** Aunque DynamoDB ofrece altísima disponibilidad (99,99%) y latencia de un dígito de ms, el dominio universitario exige **relaciones complejas** (materias, cátedras, horarios, correlatividades, notas, reportes con `JOIN`s) y **control estricto de cupos y duplicados**. Sin experiencia previa en diseño *single-table* NoSQL, DynamoDB en 10 semanas aumenta el riesgo de bugs y encarece los reportes. **RDS PostgreSQL Multi-AZ** resuelve ACID, unicidad, integridad referencial y reportes en 10 semanas (con réplica de lectura para reportes). *(Si se mantuviera DynamoDB para inscripciones, sería obligatorio usar `TransactWriteItems` y `ConditionExpression: cupo > 0`).* |
| **Amazon ElastiCache (Redis)** | **SE INCORPORA** | Clave para garantizar **p95 < 800 ms** con 4.000 usuarios concurrentes y proteger a PostgreSQL de saturarse con lecturas repetitivas de materias y horarios. |
| **AWS Lambda + Amazon SQS** | **SE USAN (Desacoplados)** | **Lambda** sigue siendo ideal para generar reportes administrativos (cómputo *serverless* bajo demanda sin pagar servidores ociosos) y para pasos del batch diario, pero disparada asíncronamente por **SQS** (+ DLQ) para evitar timeouts y manejar fallas del sistema heredado. |
| **VPC (Subredes Públicas/Privadas)** | **SE CONFIGURA** | Aislamiento de red: solo el ALB (y NAT Gateway) viven en subredes públicas. Las instancias EC2, ElastiCache, RDS y Lambdas de integración viven en **subredes privadas** sin IP pública directa, bloqueando acceso desde internet. |
| **IAM + Cognito** | **SE USAN (Menor Privilegio)** | **Amazon Cognito** gestiona identidad y tokens JWT (MFA/OAuth2) de estudiantes y administrativos. **IAM Roles específicos** por servicio (EC2 solo accede a su secret, SQS y S3 puntual; Lambda solo lee réplica y escribe en carpeta `/reportes/` de S3), eliminando los permisos amplios iniciales. |
| **AWS KMS + Auditoría (CloudTrail / CloudWatch)** | **SE USAN** | **KMS** cifra en reposo RDS, S3, EBS y SQS (protegiendo datos personales). **TLS 1.2+** cifra en tránsito. **CloudTrail** audita quién tocó qué recurso en AWS, y **CloudWatch + X-Ray** proveen logs estructurados, métricas p95, trazas distribuidas y alarmas. |

---

## 1.5 Diagramas de la Solución

### A. Diagrama C4 — Nivel 2: Contenedores (`Campus 360`)

```text
+--------------------+         +----------------------+
| Estudiantes        |         | Administrativos      |
| (Web / App Móvil)  |         | (Web)                |
+---------+----------+         +----------+-----------+
          |                               |
          | HTTPS (JSON / TLS 1.2+)       | HTTPS
          v                               v
+-------------------------------------------------------------------+
| Límite del Sistema: Plataforma Campus 360 (AWS)                   |
|                                                                   |
|  +------------------------+      +-----------------------------+  |
|  | Web SPA (Static Assets)|      | App Móvil Nativa / Híbrida  |  |
|  | [CloudFront + S3 Priv] |      | [SQLite Local - Repo Sync]  |  |
|  +-----------+------------+      +--------------+--------------+  |
|              | HTTPS / JWT                      | HTTPS / Sync    |
|              +----------------+-----------------+                 |
|                               v                                   |
|               +-------------------------------+                   |
|               | Balanceador / Gateway + WAF   |                   |
|               | [AWS ALB + WAF + Cognito Auth]|                   |
|               +---------------+---------------+                   |
|                               | HTTP (VPC Privada)                |
|                               v                                   |
|  +-------------------------------------------------------------+  |
|  | Backend Monolito Modular (Arquitectura Hexagonal)           |  |
|  | [EC2 Auto Scaling Group - Multi-AZ]                         |  |
|  | Módulos: Catálogo | Inscripciones | Cupos | ACL Legacy      |  |
|  +----+-------------+--------------------+------------------+--+  |
|       |             |                    |                  |     |
|       | Lee/Escribe | ACID/Locks         | Encola           | ACL |
|       v             v                    v                  v     |
|  +---------+   +----------+        +-----------+     +---------+  |
|  | Caché   |   | BD Core  |        | Cola Msj  |     | Cola    |  |
|  | [Redis] |   | [RDS PG  |        | [SQS Rep] |     | [SQS    |  |
|  +---------+   | Multi-AZ]|        +-----+-----+     | Legacy] |  |
|                +----+-----+              |           +----+----+  |
|                     |                    |                |       |
|                     | Replicación        v                v       |
|                     |              +-----------+     +---------+  |
|                     |              | Generador |     | Worker  |  |
|                     +------------->| Reportes  |     | Sync    |  |
|                       (Read Repl.) | [Lambda]  |     | [Lambda]|  |
|                                    +-----+-----+     +----+----+  |
|                                          |                |       |
|                                          v                |       |
|                                    +-----------+          |       |
|                                    | Almacén   |          |       |
|                                    | [S3 Priv +|          |       |
|                                    |   KMS]    |          |       |
|                                    +-----------+          |       |
+-----------------------------------------------------------+-------+
                                                            | HTTPS/VPN
                                                            | (Circuit Breaker)
                                                            v
                                             +---------------------------+
                                             | Sistema Académico         |
                                             | Heredado (On-Premise/Ext) |
                                             +---------------------------+

  *(Transversal: Batch Diario en Step Functions/Lambda lee RDS/S3 -> transforma -> guarda en S3/RDS)*
  *(Transversal: Todos los contenedores envían logs/métricas/trazas a CloudWatch & X-Ray)*
```

### B. Diagrama de Despliegue en AWS (Multi-AZ y Seguridad de Red)

```text
[Usuarios Internet] ---> [Route 53 (DNS)] ---> [CloudFront + AWS WAF] ---> [S3 Privado (Frontend Web)]
                                                         |                    (acceso vía OAC + KMS)
                                                         v (Tráfico API HTTPS)
+====================================================================================================+
| AWS Cloud - Región (ej. us-east-1)                                                                 |
|  +----------------------------------------------------------------------------------------------+  |
|  | VPC Campus 360 (10.0.0.0/16)                                                                 |  |
|  |                                                                                              |  |
|  |   ZONA DE DISPONIBILIDAD A (AZ-a)            |   ZONA DE DISPONIBILIDAD B (AZ-b)             |  |
|  |   +---------------------------------------+  |   +---------------------------------------+   |  |
|  |   | Subred Pública A                      |  |   | Subred Pública B                      |   |  |
|  |   |  [ALB Nodo A] <---- (Balanceo) -----> |  |   |  [ALB Nodo B]                         |   |  |
|  |   |  [NAT Gateway A]                      |  |   |  [NAT Gateway B]                      |   |  |
|  |   +-------------------+-------------------+  |   +-------------------+-------------------+   |  |
|  |                       |                      |                       |                       |  |
|  |   +-------------------v-------------------+  |   +-------------------v-------------------+   |  |
|  |   | Subred Privada App A                  |  |   | Subred Privada App B                  |   |  |
|  |   |  [EC2 Backend 1..N] (Auto Scaling)    |  |   |  [EC2 Backend 1..N] (Auto Scaling)    |   |  |
|  |   |  (IAM Role: AppRole - menor privil.)  |  |   |  (IAM Role: AppRole - menor privil.)  |   |  |
|  |   |  [AWS Lambda (VPC) - Reportes/Sync]   |  |   |  [AWS Lambda (VPC) - Reportes/Sync]   |   |  |
|  |   +-------------------+-------------------+  |   +-------------------+-------------------+   |  |
|  |                       |                      |                       |                       |  |
|  |   +-------------------v-------------------+  |   +-------------------v-------------------+   |  |
|  |   | Subred Privada Datos A                |  |   | Subred Privada Datos B                |   |  |
|  |   |  [ElastiCache Redis Primario] --------+--+-->|  [ElastiCache Redis Réplica]          |   |  |
|  |   |  [RDS PostgreSQL Primario] ===(Sync)==+==+==>|  [RDS PostgreSQL Standby (Failover)]  |   |  |
|  |   |                                       |  |   |  [RDS PostgreSQL Read Replica]        |   |  |
|  |   +---------------------------------------+  |   +---------------------------------------+   |  |
|  +----------------------------------------------------------------------------------------------+  |
|                                                                                                    |
|  Servicios Gestionados Regionales & Gobernanza:                                                    |
|  - [Amazon Cognito] (Auth) | [Amazon SQS + DLQ] (Colas cifradas KMS) | [S3 Privado + KMS] (Archivos)|
|  - [AWS KMS] (Llaves cifrado) | [CloudWatch + X-Ray] (Monitoreo/Alertas) | [CloudTrail] (Auditoría) |
+====================================================================================================+
                                               |
                                   (VPN Site-to-Site / TLS)
                                               v
                                   [Sistema Académico Heredado]
```

---

# CONSIGNA 2: Evaluación, Análisis Cuantitativo y Validación Arquitectónica

## 2.1 Metodología de Evaluación Seleccionada: ATAM

### Elección y Justificación
Se selecciona **ATAM (*Architecture Tradeoff Analysis Method*)** y se descarta SAAM como método único.
* **Por qué ATAM y no SAAM:** **SAAM** está enfocado casi exclusivamente en evaluar la **modificabilidad** frente a cambios futuros. **Campus 360**, en cambio, presenta fuertes tensiones entre **múltiples atributos de calidad críticos simultáneamente**: rendimiento (p95 < 800 ms con 4.000 concurrentes), disponibilidad (99,95%), consistencia estricta (cupos sin duplicados), seguridad (PII) y modificabilidad/resiliencia ante un sistema heredado inestable, todo bajo un presupuesto y plazo restringido. ATAM está diseñado precisamente para evaluar cómo las decisiones arquitectónicas afectan múltiples atributos a la vez y descubrir los *trade-offs* y riesgos.

### Propósito, Participantes y Resultados de ATAM
* **Propósito:** Analizar sistemáticamente si la arquitectura diseñada satisface los objetivos y escenarios de calidad del negocio antes de invertir en la construcción completa, descubriendo riesgos tempranos cuando corregirlos es económico.
* **Participantes (*Stakeholders*) convocados:**
  1. *Arquitecto de software* (presenta y defiende las decisiones).
  2. *Representantes de Negocio / Autoridades universitarias* (definen prioridades: apertura de inscripciones sin caídas, plazos de 10 semanas).
  3. *Desarrolladores del equipo* (evalúan viabilidad técnica en 10 semanas).
  4. *Operaciones / SRE / Cloud AWS* (evalúan despliegue, Multi-AZ, monitoreo y recuperación).
  5. *Especialista en Seguridad* (evalúa protección de datos, IAM, KMS, S3, WAF).
  6. *DBA / Datos* (evalúa concurrencia de cupos, índices y reportes).
  7. *Responsable del Sistema Heredado* (aporta restricciones reales del sistema legacy).
  8. *Representante de usuarios (Estudiantes/Administrativos)* (valida uso offline móvil y tiempos de respuesta).
* **Resultados que permite obtener:** Árbol de Utilidad (*Utility Tree*) priorizado, lista de **Escenarios prioritarios**, **Riesgos** y **No-Riesgos**, **Puntos de Sensibilidad**, **Trade-off Points** y **Temas de Riesgo** (*Risk Themes*) vinculados a objetivos del negocio.

---

## 2.2 Escenarios de Calidad Concretos y Verificables

Siguiendo la estructura de 6 partes (Fuente, Estímulo, Ambiente, Artefacto, Respuesta, Medida):

1. **Escenario de Rendimiento (Consultas en pico):**
   * **Fuente:** Estudiantes (web y móvil).
   * **Estímulo:** Realizan consultas simultáneas de materias, horarios y cupos disponibles.
   * **Ambiente:** Período de inscripción con **4.000 usuarios concurrentes** (y sistema heredado degradado).
   * **Artefacto:** ALB + Backend EC2 + ElastiCache Redis + RDS.
   * **Respuesta:** El sistema resuelve las lecturas desde caché/BD sin saturarse y devuelve los resultados.
   * **Medida:** Al menos el **95 % (p95)** de las consultas responde en **menos de 800 ms**.

2. **Escenario de Disponibilidad (Falla de infraestructura):**
   * **Fuente:** Falla de hardware o caída de una Zona de Disponibilidad (AZ-a).
   * **Estímulo:** Deja de responder una instancia EC2 del backend y el nodo primario de RDS.
   * **Ambiente:** Período crítico de inscripciones en operación normal.
   * **Artefacto:** ALB, Auto Scaling Group Multi-AZ y RDS Multi-AZ.
   * **Respuesta:** El ALB detecta el fallo vía *health check* y redirige el tráfico a las instancias de la AZ-b; RDS ejecuta *failover* automático hacia la réplica *standby* y el Auto Scaling lanza un reemplazo.
   * **Medida:** La disponibilidad mensual acumulada durante inscripciones se mantiene **$\ge 99,95\%$** ($\le 21,6\text{ min}$ de caída en 30 días) y el tráfico web se redirige en **$< 15\text{ segundos}$**.

3. **Escenario de Seguridad (Protección de datos en reposo y acceso):**
   * **Fuente:** Atacante externo o usuario autenticado no autorizado.
   * **Estímulo:** Intenta acceder directamente a URLs del bucket S3 de certificados/reportes o escalar privilegios desde un componente comprometido.
   * **Ambiente:** Operación normal en producción.
   * **Artefacto:** Amazon S3, IAM, KMS y Cognito.
   * **Respuesta:** S3 rechaza todo acceso público; el backend solo entrega *Pre-signed URLs* tras validar identidad y pertenencia del estudiante; los roles IAM restringen acciones al mínimo indispensable y los archivos están cifrados con KMS.
   * **Medida:** **100 %** de los intentos no autorizados son bloqueados (HTTP 403) y quedan registrados en **CloudTrail / logs de auditoría** en menos de 1 minuto.

4. **Escenario de Modificabilidad (Aislamiento del sistema heredado):**
   * **Fuente:** Equipo de mantenimiento del sistema académico heredado.
   * **Estímulo:** Modifica el formato de intercambio (ej. de XML a REST/JSON) o cambia reglas de validación de su API.
   * **Ambiente:** Mantenimiento evolutivo post-lanzamiento.
   * **Artefacto:** Módulo Adaptador / Anti-Corruption Layer (ACL) de Integración Legacy.
   * **Respuesta:** El cambio se absorbe modificando únicamente el adaptador de salida y su mapeo de datos.
   * **Medida:** **0 líneas modificadas** en los módulos de Dominio de Inscripciones, Cupos o UI; el cambio se implementa y despliega en **$\le 2$ días** con pruebas de contrato verdes.

*(Escenario complementario clave del caso — Consistencia/Concurrencia):*
* **Escenario de Consistencia:** **4.000** usuarios concurrentes intentan inscribirse al último cupo disponible (`cupo = 1`) o reintentan por error de red en la misma materia $\implies$ **0 sobrecupos** y **0 inscripciones duplicadas** gracias a transacciones ACID + restricción `UNIQUE`.

---

## 2.3 Riesgos, Puntos de Sensibilidad y Trade-off Points

### Puntos de Sensibilidad (*Sensitivity Points*)
* **Cantidad de instancias EC2 y política de Auto Scaling + TTL de Redis:** Afectan directamente la latencia **p95 (< 800 ms)** bajo 4.000 concurrentes. Si el TTL de Redis es muy largo, los usuarios ven cupos desactualizados; si es muy corto o la caché es pequeña, las consultas golpean a RDS y sube la latencia.
* **Tamaño del pool de conexiones a RDS PostgreSQL:** Un parámetro mal calibrado puede agotar conexiones de la base de datos bajo picos de concurrencia aunque sobren CPUs en EC2.
* **Tiempo de *failover* de RDS Multi-AZ y *health checks* del ALB:** Determinan el MTTR real y, por lo tanto, si se cumple o no el **99,95%** de disponibilidad.

### Trade-off Points (Cómo mejorar un atributo afecta a otros, costos y complejidad)
1. **Incorporar ElastiCache (Redis) para Rendimiento:**
   * *Mejora:* Latencia de consultas (baja de segundos a milisegundos) y escalabilidad de lectura.
   * *Empeora:* Introduce complejidad de invalidación de caché y riesgo de **consistencia eventual** (un estudiante puede ver "1 cupo disponible" en caché cuando acaba de agotarse en PostgreSQL; se mitiga validando siempre la escritura final contra PostgreSQL). Aumenta el **costo mensual** y operación.
2. **Desplegar Multi-AZ (RDS Multi-AZ + 2 AZs en EC2 + NAT Gateways) para Disponibilidad:**
   * *Mejora:* Elimina SPOFs y acerca al objetivo del **99,95%**.
   * *Empeora:* **Duplica el costo** de cómputo base, base de datos y tráfico inter-AZ (impactando el *presupuesto limitado*), y agrega una ligera latencia de escritura en RDS por replicación síncrona entre zonas.
3. **Asincronismo con SQS + ACL + Circuit Breaker para el Sistema Heredado:**
   * *Mejora:* Disponibilidad y resiliencia de Campus 360 (el fallo del legacy no tumba las inscripciones).
   * *Empeora:* Complejidad operativa (monitorear colas DLQ, garantizar idempotencia) y **consistencia eventual** entre Campus 360 y el sistema heredado (un cambio tarda segundos/minutos en reflejarse en el sistema viejo).
4. **Cifrado KMS, VPC Privada, WAF y Auditoría para Seguridad:**
   * *Mejora:* Confidencialidad, integridad y cumplimiento normativo.
   * *Empeora:* Aumenta costos (KMS, WAF, NAT Gateways), agrega mínima latencia de cifrado/inspección y eleva la complejidad de configuración en un plazo de 10 semanas.

### Principales Riesgos Arquitectónicos Residuales
1. **Riesgo en Persistencia como techo de disponibilidad / cuello de botella de escritura:** Aunque EC2 escale horizontalmente, todas las escrituras de inscripción convergen en el nodo primario de RDS PostgreSQL. Si el bloqueo (*locking*) sobre una misma fila de cupo es muy alto (contención extrema sobre una materia muy demandada), puede generar cola de transacciones y latencia.
2. **Riesgo de desfase por sincronización asíncrona con el Sistema Heredado y Offline Móvil:** Si un estudiante tenía aprobada o rechazada una correlatividad en el sistema heredado hace 5 minutos pero aún no sincronizó en Campus 360 (o en el SQLite offline del móvil), puede intentar inscribirse con datos desactualizados.
3. **Riesgo de plazo (10 semanas):** Implementar Multi-AZ, Terraform/IaC, ACL, Redis, SQS y app offline con equipo reducido puede generar **deuda técnica** si no se automatiza desde la semana 1.

---

## 2.4 Evaluación Cuantitativa del Escenario de Disponibilidad

### Datos del problema
* Topología original (en serie):
  * Backend: $A_{\text{backend}} = 99\% = 0.99$
  * Persistencia: $A_{\text{persistencia}} = 99,9\% = 0.999$
* Topología propuesta:
  * Se agrega un segundo Backend idéntico ($A_{\text{backend2}} = 0.99$) en **paralelo** con el primero.
  * El bloque paralelo del Backend sigue conectado en **serie** con la Persistencia ($0.999$).
* Supuestos ideales: independencia estadística, conmutación instantánea, distribuidor sin fallas.

### Paso 1: Cálculo de disponibilidad total — Arquitectura Original (Serie)
En una topología en serie, ambos componentes deben estar operativos simultáneamente:
$$A_{\text{original}} = A_{\text{backend}} \times A_{\text{persistencia}}$$
$$A_{\text{original}} = 0.99 \times 0.999 = 0.98901$$
$$A_{\text{original}} = \mathbf{98,901\%} \approx \mathbf{98,90\%}$$

### Paso 2: Cálculo de disponibilidad total — Arquitectura con Redundancia
Primero calculamos la disponibilidad del conjunto paralelo de Backends (solo falla si caen **ambos** al mismo tiempo, donde la probabilidad de falla individual es $1 - 0.99 = 0.01$):
$$A_{\text{backend\_paralelo}} = 1 - (1 - 0.99)(1 - 0.99) = 1 - (0.01 \times 0.01) = 1 - 0.0001 = 0.9999 \text{ (}\mathbf{99,99\%}\text{)}$$

Ahora conectamos ese bloque redundante en serie con la Persistencia:
$$A_{\text{nueva}} = A_{\text{backend\_paralelo}} \times A_{\text{persistencia}}$$
$$A_{\text{nueva}} = 0.9999 \times 0.999 = 0.9989001$$
$$A_{\text{nueva}} = \mathbf{99,89001\%} \approx \mathbf{99,89\%}$$

### Paso 3: ¿Alcanza el objetivo del 99,95 %? y Cálculo de Downtime Mensual
* **Comparación con el objetivo:**
  **NO, la segunda alternativa NO alcanza el objetivo del 99,95 %**, ya que:
  $$99,89\% < 99,95\%$$
  *Explicación matemática clave:* En una cadena en serie, **la disponibilidad global nunca puede superar la del componente más débil**. Aunque el backend subió a $99,99\%$, la **Persistencia sigue en $99,9\%$ ($0.999$)** y actúa como cuello de botella/techo limitante. Para alcanzar o superar el $99,95\%$, es obligatorio **hacer redundante o mejorar también la capa de Persistencia** (ej. pasar a RDS Multi-AZ $99,95\%$ —que con $0.9999 \times 0.9995 = 99,94\%$ sigue justísimo— o utilizar servicios con SLA de $99,99\%$ como DynamoDB o Aurora Multi-AZ / clústeres de mayor disponibilidad).

* **Tiempo máximo de indisponibilidad permitido en un mes de 30 días (para 99,95 %):**
  1. Minutos totales en 30 días: $30\text{ días} \times 24\text{ horas} \times 60\text{ min} = \mathbf{43.200\text{ minutos}}$.
  2. Porcentaje de caída permitido: $1 - 0.9995 = 0.0005$ ($0,05\%$).
  3. **Downtime máximo permitido:**
     $$\text{Downtime}_{\max} = 43.200 \times 0.0005 = \mathbf{21,6\text{ minutos al mes}}\text{ (21 min 36 seg)}$$
  *(Comparativa ilustrativa: la arquitectura original de $98,901\%$ tendría $\sim 474,8\text{ min}$ de caída mensual, y la segunda alternativa de $99,89\%$ tendría $\sim 47,5\text{ min}$ de caída mensual —más del doble de lo permitido por el SLA).*

### Paso 4: Por qué los valores teóricos NO garantizan disponibilidad real en Cloud
En una infraestructura cloud real (como AWS), las fórmulas matemáticas son solo una **cota optimista ideal** por las siguientes razones:

1. **Dependencias compartidas (Ruptura de la independencia estadística):**
   El supuesto asume que si cae el Backend 1, la probabilidad de que caiga el Backend 2 sigue siendo $1\%$. En la realidad, si ambos backends están en la **misma Zona de Disponibilidad (AZ)**, comparten red, energía y rack; un corte en esa AZ tumba a los dos simultáneamente. También comparten **fallas de código o configuración**: un *bug* en el despliegue, un *memory leak* ante un dato malformado o una migración destructiva en la BD tumbarán **ambas instancias a la vez** (*modo común de falla*).
2. **El mecanismo de distribución no es perfecto (Nuevo SPOF / Cuello de botella):**
   El supuesto ignora fallas en el distribuidor. En la realidad, el **Load Balancer (ALB)**, el **DNS** o el **API Gateway** están en serie delante de los backends: si se saturan, se configuran mal o falla el certificado TLS, ninguno de los dos backends recibe tráfico.
3. **La conmutación (*failover*) NO es instantánea:**
   Detectar que una instancia murió mediante *health checks* (ej. 3 fallos cada 10s = 30s) y promover una réplica en RDS Multi-AZ (60–120 segundos) consume minutos reales de indisponibilidad, además de que durante la conmutación se pierden conexiones activas en curso y se vacían cachés (*cold caches*).
4. **Cascadas por saturación y mecanismos de recuperación:**
   Si cae 1 de los 2 backends durante el pico de 4.000 usuarios, el backend sobreviviente recibe de golpe **el 100% de la carga**; si no tiene margen de capacidad (*headroom*), puede colapsar por agotamiento de CPU/memoria (*cascading failure*), tirando el servicio completo.

---

## 2.5 Estrategia de Validación Previa a Producción y Plan de Revisión

Para no descubrir estos problemas el día de la inscripción, se implementa una estrategia de **evaluación dinámica y verificación automática** previa al lanzamiento:

### 1. Pruebas, Métricas y Evidencias Concretas
| Atributo a validar | Tipo de prueba / Mecanismo | Métrica y Evidencia de Aprobación |
| :--- | :--- | :--- |
| **Rendimiento y Escalabilidad** | **Pruebas de carga y estrés** en ambiente *Staging* idéntico a producción usando **k6** o **JMeter**, simulando **4.000 usuarios virtuales concurrentes** con rampa y picos. | Evidencia: Reporte de ejecución mostrando **p95 < 800 ms**, tasa de error 5xx $< 0,1\%$ y verificación de disparo correcto del **Auto Scaling** en CloudWatch. |
| **Consistencia y Concurrencia** | **Prueba de estrés de contención extrema:** 500 hilos concurrentes disparando al mismo instante contra una comisión con `cupo = 10` y reintentos duplicados del mismo estudiante. | Evidencia: Consulta SQL post-prueba verificando exactamente **10 inscriptos**, `cupo_disponible = 0` (nunca negativo) y **0 filas duplicadas**. |
| **Disponibilidad y Resiliencia** | **GameDay / Chaos Testing controlado** en Staging: (a) terminar manualmente 1 instancia EC2 bajo carga; (b) forzar *Reboot with Failover* en RDS Multi-AZ; (c) simular timeouts del Sistema Heredado. | Evidencia: Tiempos medidos en **CloudWatch / X-Ray**: ALB redirige en $< 15\text{ s}$; RDS completa failover dentro del presupuesto de caída; las inscripciones siguen operando sin bloquearse ante caída del legacy (mensajes en SQS). |
| **Seguridad y Auditoría** | **Análisis de configuración + Pentesting básico:** Escaneo con *AWS Trusted Advisor / IAM Access Analyzer*, intento de acceso anónimo por HTTP directo a URLs de S3, pruebas de autorización horizontal (estudiante A intentando ver notas del estudiante B). | Evidencia: Reporte de **0 buckets públicos**, políticas IAM validadas sin `*:*`, cifrado KMS verificado en RDS/S3/SQS, intentos bloqueados (403) visibles en logs y **CloudTrail**. |
| **Offline Móvil** | **Prueba funcional E2E en modo avión:** Sincronizar la app móvil, activar modo avión y navegar por materias, horarios y comprobantes; luego reconectar y verificar resincronización. | Evidencia: Grabación/reporte QA con consultas offline exitosas en $< 200\text{ ms}$ desde SQLite local. |
| **Mantenibilidad (Prevención continua)** | **Fitness Functions en CI/CD:** Pruebas de arquitectura automatizadas (ej. ArchUnit / NetArchTest / dependency-cruiser) + pruebas de contrato del ACL. | Evidencia: Pipeline bloquea cualquier *merge* que acople el Dominio directo a infraestructura o rompa límites entre módulos. |

### 2. ¿Qué decisiones arquitectónicas revisar si fallan los objetivos?
* **Si el rendimiento falla (`p95 > 800 ms`):**
  * Revisar *hit ratio* de ElastiCache Redis y ajustar TTL / pre-calentamiento (*cache warming*) antes de abrir inscripciones.
  * Optimizar índices en RDS PostgreSQL, analizar *slow query log* o escalar verticalmente el tipo de instancia de RDS / EC2.
* **Si la disponibilidad proyectada no alcanza `99,95%`:**
  * Tal como demostró el cálculo de Consigna 2.4, el cuello de botella está en la persistencia: migrar el motor transaccional a **Amazon Aurora PostgreSQL Multi-AZ** (failover más rápido y SLA mayor) o implementar el flujo crítico de inscripciones sobre **DynamoDB con `TransactWriteItems` (SLA 99,99%)** complementado con cola SQS para desacoplar completamente la escritura de la base relacional (*Queue-Based Load Leveling*).
* **Si la contención de locks en PostgreSQL degrada la inscripción masiva:**
  * Introducir **pre-reserva de cupo en Redis (decremento atómico con Lua / `DECR`) + encolamiento en SQS** para que los workers persistan ordenadamente en PostgreSQL sin ahogar la base de datos por bloqueos simultáneos.
* **Si el plazo de 10 semanas se ve comprometido:**
  * Aplicar recorte de alcance controlado (priorización MoSCoW): postergar el **módulo de recomendaciones (Blackboard)** y los reportes administrativos secundarios a la Fase 2, asegurando 100% de calidad en inscripciones, seguridad y disponibilidad.
