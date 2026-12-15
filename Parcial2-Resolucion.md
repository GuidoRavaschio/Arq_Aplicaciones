A continuación se presenta la resolución completa e integral del **Taller Integrador: Arquitectura Cloud (VentaSur)** elaborada exclusivamente con base en el material adjunto (*Consigna del Taller* y *Apunte Integral de Estudio*), abarcando la totalidad de los pasos solicitados, los **Diagramas de Despliegue (Vista Física)** y el desarrollo completo para ambos enfoques (**Enfoque 1: Migración a Cloud / Rehost** y **Enfoque 2: Modernización Selectiva / Microservicios e Incremental**).

---

## 0. Contexto, Sistema AS-IS y Reglas No Negociables

* **Desafío:** VentaSur debe migrar su plataforma de ventas desde su datacenter hacia la nube **sin detener el checkout**, iniciando la transición en **3 meses**, conociendo el costo operativo mensual y comparando calidad arquitectónica vs. costo.
* **Sistema AS-IS:**
  `Clientes web/móvil --(HTTPS)--> Monolito (Catálogo + Pedidos + Notificaciones) --> SQL compartida (datacenter)`
  `Monolito --(llamada síncrona SOAP)--> ERP legacy (on-premises)`
  * El monolito comparte despliegues y base de datos entre funcionalidades.
  * *Catálogo* concentra muchas lecturas; *Pedidos* requiere integridad de datos; si el *ERP* no responde, las operaciones se demoran o fallan.
* **Reglas que no se pueden negociar:**
  1. **Disponibilidad:** $99,9\%$ mensual para ventas (máximo $43,2\text{ min/mes}$ de caída sobre $720\text{ h}$); aplicación desplegada en al menos **2 zonas de disponibilidad (AZ)**.
  2. **Recuperación:** $\text{RPO de pedidos} \le 15\text{ min}$ y $\text{RTO objetivo} \le 30\text{ min}$.
  3. **Seguridad:** Base de datos privada, cifrado y permisos de mínimo privilegio.
  4. **Escalabilidad:** Atender picos ($60\text{ h/mes}$) sin sobredimensionar permanentemente la solución.
  5. **Integración:** El ERP puede estar caído **$2\text{ horas}$ ($120\text{ min}$)**; las operaciones pendientes deben poder recuperarse sin frenar ventas.
  6. **Evolución:** En la alternativa **B**, *Catálogo* debe poder cambiar sin redesplegar *Pedidos*.

---

## 1. Paso 1: Tres Elecciones Arquitectónicas Previas

1. **Responsabilidades (¿Qué necesita independencia real?):**
   * **Catálogo:** Concentra la mayor parte de las lecturas (picos promocionales) y cambia por reglas comerciales/marketing $\rightarrow$ requiere **escalado independiente e independencia de despliegue**.
   * **Pedidos:** Núcleo transaccional crítico con integridad ACID $\rightarrow$ requiere **consistencia fuerte y estabilidad**.
   * **Notificaciones e Integración con ERP:** Son efectos secundarios y dependencias externas lentas/inestables. *Pregunta guía:* Si Notificaciones (o el ERP) deja de funcionar, **NO** debe impedir que un cliente confirme un pedido $\rightarrow$ requieren **comunicación asíncrona** mediante cola + worker con reintentos e idempotencia.
2. **Datos (Autoridad de escritura):**
   * **Pedidos** conserva la autoridad exclusiva de escritura sobre las órdenes confirmadas y su máquina de estados (`PENDING`, `CONFIRMED`, etc.). Ningún servicio nuevo modifica tablas ajenas directamente sin contrato.
   * En la alternativa **B**, si *Catálogo* lee inicialmente de una proyección replicada o de la BD compartida, solo el dueño del dato escribe; en la transición final *Catálogo* posee su propio esquema/base y expone APIs/eventos.
3. **Convivencia (Migración sin detener el checkout):**
   * Se aplica el patrón **Strangler Fig** detrás de un balanceador/API Gateway, combinando **AWS DMS (Full load + CDC)** para replicar datos hacia RDS sin cortes prolongados, el patrón **Transactional Outbox** para emitir eventos sin *dual write*, y **adaptadores (Anti-Corruption Layer — ACL)** hacia el ERP legacy conectado por **AWS Site-to-Site VPN**.

---

## 2. Paso 2: Diseño de Alternativas, Diagramas de Despliegue y Ambos Enfoques

Siguiendo la guía de diagramación de la **Sección 2.3 (Diagrama de Despliegue — UML / Vista Física)** del apunte, los diagramas representan **Nodos** (entornos de ejecución en la nube y on-premises), **Artefactos** ejecutándose dentro de cada nodo, **canales/protocolos de red**, y su agrupación en **Región (`us-east-1`), VPC, Zonas de Disponibilidad (`AZ1` y `AZ2`) y Subredes Públicas/Privadas**.

---

### 2.1 Enfoque 1 — Migración a Cloud: Alternativa A (Rehost del Monolito + Replatform de BD)

#### A. Diagrama de Despliegue (Vista Física — Alternativa A)

```text
+---------------------------------------------------------------------------------------------------+
| <<Cliente>>                                                                                       |
|   [Artefacto: Navegador Web / App Móvil]                                                          |
+-------------------------------------------------+-------------------------------------------------+
                                                  | HTTPS (443)
                                                  v
+---------------------------------------------------------------------------------------------------+
| <<Cloud: AWS — Región us-east-1>>                                                                 |
| +-----------------------------------------------------------------------------------------------+ |
| | <<VPC VentaSur>>                                                                              | |
| |                                                                                               | |
| |  +--- <<Subred Pública (AZ1 & AZ2)>> ------------------------------------------------------+  | |
| |  |  +---------------------------------------+     +-----------------+  +-----------------+ |  | |
| |  |  | <<Nodo: Application Load Balancer>>   |     | <<Nodo: NAT GW1>|  | <<Nodo: NAT GW2>| |  | |
| |  |  | [Artefacto: ALB Multi-AZ + TLS]       |     | (AZ1, IP Fija)  |  | (AZ2, IP Fija)  | |  | |
| |  |  +---------+-------------------+---------+     +--------+--------+  +--------+--------+ |  | |
| |  +------------|-------------------|------------------------|--------------------|----------+  | |
| |               | HTTP (8080)       | HTTP (8080)            ^ HTTPS              ^ HTTPS       | |
| |               v                   v                        |                    |             | |
| |  +--- <<Subred Privada Aplicación — AZ1>> ---+  +--- <<Subred Privada Aplicación — AZ2>> ---+ | |
| |  | +---------------------------------------+ |  | +---------------------------------------+ | | |
| |  | | <<Nodo: EC2 t3.medium (Base 1)>>      | |  | | <<Nodo: EC2 t3.medium (Base 2)>>      | | | |
| |  | | [Artefacto: Monolito (Cat+Ped+Notif)] | |  | | [Artefacto: Monolito (Cat+Ped+Notif)] | | | |
| |  | | <<Nodo: EBS gp3 40 GB>>               | |  | | <<Nodo: EBS gp3 40 GB>>               | | | |
| |  | +---------------------------------------+ |  | +---------------------------------------+ | | |
| |  | +---------------------------------------+ |  | +---------------------------------------+ | | |
| |  | | <<Nodo: EC2 t3.medium (Pico +1, 60h)>>| |  | | <<Nodo: EC2 t3.medium (Pico +2, 60h)>>| | | |
| |  | | [Artefacto: Monolito (Auto Scaling)]  | |  | | [Artefacto: Monolito (Auto Scaling)]  | | | |
| |  | +---------------------------------------+ |  | +---------------------------------------+ | | |
| |  | (Ajuste obligatorio: + Cola SQS/Outbox) | |  | (Ajuste obligatorio: + Cola SQS/Outbox) | | | |
| |  +--------------------+----------------------+  +--------------------+----------------------+ | |
| |                       | TCP/SQL (5432)                               | TCP/SQL (5432)         | |
| |                       v                                              v                        | |
| |  +--- <<Subred Privada Datos — AZ1>> --------+  +--- <<Subred Privada Datos — AZ2>> --------+ | |
| |  | +---------------------------------------+ |  | +---------------------------------------+ | | |
| |  | | <<Nodo: RDS PostgreSQL Primary>>      | |==| | <<Nodo: RDS PostgreSQL Standby>>      | | | |
| |  | | [db.t3.medium, 250 GB gp3 + Backups]  | |  | | [Replicación Síncrona Multi-AZ]       | | | |
| |  | +---------------------------------------+ |  | +---------------------------------------+ | | |
| |  +-------------------------------------------+  +-------------------------------------------+ | |
| |                                                                                               | |
| |  [VPC Gateway Endpoint (Privado)] --> <<Servicio: Amazon S3 Standard (400 GB)>>               | |
| |  [Telemetría y Logs] --------------> <<Servicio: Amazon CloudWatch (60 GB logs + alarmas)>>   | |
| |  [Enlace Híbrido] -----------------> <<Nodo: Virtual Private Gateway (Site-to-Site VPN)>>     | |
| +-------------------------------------------------------+---------------------------------------+ |
+---------------------------------------------------------|-----------------------------------------+
                                                          | Túnel IPsec cifrado / SOAP (síncrono en A pura;
                                                          v diferido con ajuste)
+---------------------------------------------------------------------------------------------------+
| <<On-Premises: Datacenter VentaSur>>                                                              |
|   +-------------------------------------------------------------------------------------------+   |
|   | <<Nodo: Servidor Corporativo ERP>>                                                        |   |
|   |   [Artefacto: ERP Legacy (Servicios SOAP)]                                                |   |
|   +-------------------------------------------------------------------------------------------+   |
+---------------------------------------------------------------------------------------------------+
```

#### B. Metodología de Migración On-Premises a AWS (Sección 5 aplicada a VentaSur)

Para ejecutar el enfoque de migración a Cloud en **3 meses (12 semanas)** sin detener el checkout, se aplican las **3 fases de AWS Prescriptive Guidance**:

1. **Fase 1 — ASSESS:**
   * **Inventario y Grafo de Dependencias:** La unidad de análisis no es la VM aislada sino la carga de trabajo y sus dependencias ocultas (DNS, certificados, SMTP, *cron jobs*, credenciales, firewall, tiempos de respuesta y procesos *batch*).
   * **Estrategia 7R aplicada a VentaSur:**
     * *Retire:* Reportes obsoletos sin uso.
     * *Retain:* ERP local (permanece on-premises).
     * *Rehost:* VMs del portal/monolito hacia **Amazon EC2** (con **AWS Transform MGN** replicando discos de forma continua hacia *Staging*).
     * *Replatform:* PostgreSQL propio hacia **Amazon RDS Multi-AZ** (parches, backups y failover administrados).
     * *Archivos:* Si la aplicación exige *filesystem* compartido POSIX inmediato (ej. facturas en carpeta compartida), usar **Amazon EFS** y evolucionar luego hacia **Amazon S3** vía **AWS DataSync** adaptando rutas/URLs.
   * **Gate de Assess:** Inventario firmado, AS-IS, 7R, RTO/RPO y TCO inicial (incluyendo doble ejecución durante 4–8 semanas de convivencia).
2. **Fase 2 — MOBILIZE:**
   * **Landing Zone (AWS Organizations + Control Tower):** Cuentas separadas (*Seguridad/Logs*, *No-Producción*, *Producción*).
   * **Seguridad e IAM:** Usuario *root* protegido, MFA, roles IAM para EC2 (nunca credenciales en código), acceso administrativo sin SSH abierto usando **AWS Systems Manager Session Manager**, *Security Groups* (stateful) encadenados (`ALB -> App 8080 -> RDS 5432`) y *NACLs* (stateless).
   * **Conectividad e Híbrido:** Pruebas obligatorias de Site-to-Site VPN (resolución DNS del ERP, puertos, latencia, sin conflicto de CIDR, e IP elástica fija de NAT Gateway o IP fija de túnel VPN si el ERP filtra por lista blanca).
   * **Observabilidad y FinOps día cero:** CloudTrail, CloudWatch, VPC Flow Logs, etiquetas obligatorias (`Project`, `Environment`, `Owner`, `CostCenter`, `MigrationWave`) y AWS Budgets.
3. **Fase 3 — MIGRATE & MODERNIZE (Olas, Cutover y Rollback):**
   * **Orden de olas:** `Ola 0: Reportes (piloto de solo lectura)` $\rightarrow$ `Ola 1: App web EC2 + enlace ERP` $\rightarrow$ `Ola 2: BD hacia RDS (AWS DMS Full Load + CDC) + archivos` $\rightarrow$ `Ola 3: Checkout y tráfico real`.
   * **Conciliación de datos:** No basta igual conteo de filas; validar *Cobertura* (filas), *Integridad* (FK/pedidos sin detalles), *Valores* (sumatorias monetarias/hashes), *Actualidad* (lag CDC) y *Operación*.
   * **Runbook de corte:** `T-48h` (congelar esquema, backups) $\rightarrow$ `T-2h` (salud destino/CDC) $\rightarrow$ `T-30min` (detener jobs/escrituras origen) $\rightarrow$ `T0` (aplicar últimos cambios, conciliar, cerrar origen) $\rightarrow$ `T+5min` (ruteo/DNS a AWS) $\rightarrow$ `T+15min` (transacción sintética) $\rightarrow$ `T+30min` (Go / retorno).
   * **Criterio Go/No-Go y Rollback:** Si hay divergencia de pedidos, falla el enlace ERP o falla facturación/cifrado, decisión **NO-GO**. Antes de admitir escrituras en AWS el rollback es simple; **después de admitir escrituras en AWS**, bajar el DNS no revierte los datos (exige reconciliación o replicación inversa).

---

### 2.2 Enfoque 2 — Modernización Selectiva / Microservicios: Alternativa B (ECS Fargate + SQS + Worker + Outbox)

#### A. Diagrama de Despliegue (Vista Física — Alternativa B)

```text
+---------------------------------------------------------------------------------------------------+
| <<Cliente>>                                                                                       |
|   [Artefacto: Navegador Web / App Móvil]                                                          |
+-------------------------------------------------+-------------------------------------------------+
                                                  | HTTPS (443)
                                                  v
+---------------------------------------------------------------------------------------------------+
| <<Cloud: AWS — Región us-east-1>>                                                                 |
| +-----------------------------------------------------------------------------------------------+ |
| | <<VPC VentaSur>>                                                                              | |
| |                                                                                               | |
| |  +--- <<Subred Pública (AZ1 & AZ2)>> ------------------------------------------------------+  | |
| |  |  +---------------------------------------+     +-----------------+  +-----------------+ |  | |
| |  |  | <<Nodo: Application Load Balancer>>   |     | <<Nodo: NAT GW1>|  | <<Nodo: NAT GW2>| |  | |
| |  |  | [Artefacto: ALB Router /v1/catalog/*  |     | (AZ1, IP Fija)  |  | (AZ2, IP Fija)  | |  | |
| |  |  |             & /v1/orders/* + TLS]     |     +--------+--------+  +--------+--------+ |  | |
| |  |  +----+-----------------------------+----+              ^                    ^          |  | |
| |  +-------|-----------------------------|-------------------|--------------------|----------+  | |
| |          | HTTP (por ruta)             | HTTP (por ruta)   | HTTPS              | HTTPS       | |
| |          v                             v                   |                    |             | |
| |  +--- <<Subred Privada Aplicación: Cluster Amazon ECS con AWS Fargate (AZ1 & AZ2)>> -------+  | |
| |  |                                                                                         |  | |
| |  |  [AZ1]                                       [AZ2]                                      |  | |
| |  |  +-----------------------------------+       +-----------------------------------+      |  | |
| |  |  | <<Contenedor Fargate: Catálogo 1>>|       | <<Contenedor Fargate: Catálogo 2>>|      |  | |
| |  |  | (1 vCPU, 2 GiB, 720h)             |       | (1 vCPU, 2 GiB, 720h)             |      |  | |
| |  |  | (+1 tarea pico 60h en AZ1)        |       | (+1 tarea pico 60h en AZ2)        |      |  | |
| |  |  +-----------------+-----------------+       +-----------------+-----------------+      |  | |
| |  |                    |                                           |                        |  | |
| |  |  +-----------------------------------+       +-----------------------------------+      |  | |
| |  |  | <<Contenedor Fargate: Pedidos 1>> |       | <<Contenedor Fargate: Pedidos 2>> |      |  | |
| |  |  | (1 vCPU, 2 GiB, 720h)             |       | (1 vCPU, 2 GiB, 720h)             |      |  | |
| |  |  | [Artefacto: API Pedidos + Outbox] |       | [Artefacto: API Pedidos + Outbox] |      |  | |
| |  |  +-----------------+-----------------+       +-----------------+-----------------+      |  | |
| |  |                    |                                           |                        |  | |
| |  |                    +---- (Relay / Outbox publica evento) ------+                        |  | |
| |  |                                        | HTTPS (VPC Endpoint / IAM)                     |  | |
| |  |                                        v                                                |  | |
| |  |                    +---------------------------------------------+                      |  | |
| |  |                    | <<Servicio Mensajería: Amazon SQS Standard>>|                      |  | |
| |  |                    | [Artefacto: Cola Eventos + DLQ]             |                      |  | |
| |  |                    +-------------------+-------------------------+                      |  | |
| |  |                                        | Pull asíncrono (Reintentos + Backoff)          |  | |
| |  |                                        v                                                |  | |
| |  |                    +---------------------------------------------+                      |  | |
| |  |                    | <<Contenedor Fargate: Worker (0,5vCPU/1GiB)>>                      |  | |
| |  |                    | [Artefacto: Consumidor Inbox/Idempotente    |                      |  | |
| |  |                    |  Notificaciones + Adaptador ERP (ACL)]      |                      |  | |
| |  |                    +-------------------+-------------------------+                      |  | |
| |  +----------------------------------------|------------------------------------------------+  | |
| |                                           |                                                   | |
| |                       TCP/SQL (5432)      |                                                   | |
| |                       v                   |                                                   | |
| |  +--- <<Subred Privada Datos — AZ1>> -----+--+  +--- <<Subred Privada Datos — AZ2>> --------+ | |
| |  | +---------------------------------------+ |  | +---------------------------------------+ | | |
| |  | | <<Nodo: RDS PostgreSQL Primary>>      | |==| | <<Nodo: RDS PostgreSQL Standby>>      | | | |
| |  | | [db.t3.medium, 250 GB gp3 + Backups]  | |  | | [Replicación Síncrona Multi-AZ]       | | | |
| |  | | [Esquema Catálogo | Esquema Pedidos]  | |  | |                                       | | | |
| |  | +---------------------------------------+ |  | +---------------------------------------+ | | |
| |  +-------------------------------------------+  +-------------------------------------------+ | |
| |                                                                                               | |
| |  [VPC Gateway Endpoint (Privado)] --> <<Servicio: Amazon S3 Standard (400 GB)>>               | |
| |  [Telemetría/Trazas] --------------> <<Servicio: CloudWatch (60 GB logs) + OpenTelemetry>>    | |
| |  [Enlace Híbrido] -----------------> <<Nodo: Virtual Private Gateway (Site-to-Site VPN)>>     | |
| +-------------------------------------------------------+---------------------------------------+ |
+---------------------------------------------------------|-----------------------------------------+
                                                          | Túnel IPsec cifrado / SOAP asíncrono
                                                          v (desde Worker con clave de idempotencia)
+---------------------------------------------------------------------------------------------------+
| <<On-Premises: Datacenter VentaSur>>                                                              |
|   +-------------------------------------------------------------------------------------------+   |
|   | <<Nodo: Servidor Corporativo ERP>>                                                        |   |
|   |   [Artefacto: ERP Legacy (Servicios SOAP)]                                                |   |
|   +-------------------------------------------------------------------------------------------+   |
+---------------------------------------------------------------------------------------------------+
```

#### B. Estrategia de Migración Incremental a Microservicios (Secciones 4, 6 y 8 aplicadas a VentaSur)

El material enfatiza que **no hay obligación de "microservicializar" todo ni hacer un Big Bang**: un monolito modular bien diseñado evita complejidad accidental cuando no se justifica distribuir. Por ello, VentaSur adopta una **Modernización Incremental (Strangler Fig)** justificada por el **Score ponderado de extracción**:
$$\text{Puntaje} = 0,30(\text{Valor}) + 0,30(\text{Separabilidad}) + 0,25(\text{Riesgo bajo}) + 0,15(\text{Aprendizaje})$$
* **Ranking:** **Catálogo (4,45)** > **Notificaciones (4,25)** > Pedidos (3,10) > Pagos (2,50).
* **Por qué empezar por Catálogo y Notificaciones/ERP:** Catálogo concentra lecturas y picos, tiene modelo acotado y no toca cobros. Notificaciones/ERP se extraen de forma asíncrona porque su caída no puede frenar el checkout. **No** se empieza por Pagos ni por el núcleo transaccional complejo en fase cero.

**Las 7 Etapas de Extracción Incremental (Etapa 0 a Etapa 6):**
* **Etapa 0 (Medir y Contratos):** Instrumentar `correlationId` / `traceId` (OpenTelemetry), pruebas de caracterización del legado y contratos OpenAPI (`GET /v1/products/{id}`) sin exponer columnas SQL internas.
* **Etapa 1 (Interceptar y Desacoplar Internamente):** Colocar el ALB/Router delante del legado; usar *Branch by Abstraction* en el código interno y un *Anti-Corruption Layer (ACL)* para traducir el modelo legacy al canónico.
* **Etapa 2 (Proyección de Lectura en Paralelo):** Un solo escritor autorizado (legado). Carga inicial (*Backfill*) + **AWS DMS (Full load + CDC)** y *Shadow Read* con comparador semántico.
* **Etapa 3 (Canary de Lecturas):** Cohorte interna $\rightarrow$ cohorte pequeña $\rightarrow$ tráfico general.
* **Etapa 4 (Transferencia de Escrituras):** Enumerar todos los escritores, drenar replicación, conciliar y pasar la fuente de verdad a Catálogo (manteniendo aislamiento lógico por esquemas/permisos en RDS Multi-AZ inicialmente, separando físicamente la BD solo si la escala futura lo justifica).
* **Etapa 5 (Integrar Notificaciones y ERP por Eventos):** En la misma transacción local en RDS, Pedidos inserta el pedido y guarda el evento en la tabla **Transactional Outbox** (evitando *Dual Write*). Un *Relay* publica a **Amazon SQS (+ DLQ)**. El **Worker** aplica **Transactional Inbox** (`processed_events`) e idempotencia al invocar al **Adaptador ERP** y enviar notificaciones.
* **Etapa 6 (Evaluar Pedidos/Stock solo si justifican):** Si a futuro se extrae Inventario/Pagos, usar transacciones locales explícitas (`PENDING`, `RESERVED`, `CONFIRMED`, `REJECTED`), **Saga Pattern** (orquestada con Step Functions y acciones compensatorias), e invariante atómico de inventario ($\text{disponible} = \text{existencias} - \text{reservas}$).

---

### 2.3 Verificación Matemática de Disponibilidad y Reglas No Negociables

Aplicando las fórmulas de **Topologías Matemáticas (Sección 1.4)** sobre $720\text{ h/mes}$ ($43.200\text{ min/mes}$), donde $99,9\%$ permite máximo **$43,2\text{ min/mes}$** de caída:

* **Alternativa A (Rehost puro):**
  * Topología en el checkout: $\text{ALB} \rightarrow (\text{VM}_1 \parallel \text{VM}_2) \rightarrow \text{RDS Multi-AZ} \rightarrow \text{VPN} \rightarrow \text{ERP SOAP síncrono}$.
  * Disponibilidad de infraestructura cloud (con $A_{\text{ALB}} = 0,9999$, $A_{\text{VM}} = 0,995$, $A_{\text{RDS Multi-AZ}} = 0,9995$):
    $$A_{\text{VMs}} = 1 - (1 - 0,995)^2 = 0,999975$$
    $$A_{\text{cloud A}} = 0,9999 \times 0,999975 \times 0,9995 \approx \mathbf{99,937\%}$$
  * **Falla crítica ante caída del ERP (Regla Slide 4):** Si el ERP local cae $2\text{ horas}$ ($120\text{ min}$) y el monolito realiza llamadas síncronas, el checkout colapsa durante esos $120\text{ min}$:
    $$A_{\text{real A con caída ERP}} = \frac{43.200 - 120}{43.200} \times 100 = \mathbf{99,72\%} < 99,9\%$$
  * **Conclusión (Regla Slide 4):** Un rehost puro de **A NO cumple** la regla de integración ni el SLA del $99,9\%$. Para ser válida, **requiere un ajuste obligatorio** (agregar SQS + hilo/worker asíncrono en el monolito, cuyo costo y desarrollo deben contemplarse). Además, A tampoco cumple el escalado granular de Catálogo ni la evolución independiente.

* **Alternativa B (Modernización Selectiva):**
  * El checkout síncrono solo depende de $\text{ALB} \rightarrow (\text{Pedidos}_1 \parallel \text{Pedidos}_2) \rightarrow \text{RDS Multi-AZ}$, porque Notificaciones y ERP están desacoplados detrás de **Outbox + SQS + Worker**.
  * Con $A_{\text{ALB}} = 0,9999$, $A_{\text{tarea}} = 0,999$ (en AZ distintas), $A_{\text{RDS Multi-AZ}} = 0,9995$:
    $$A_{\text{Pedidos}} = 1 - (1 - 0,999)^2 = 0,999999$$
    $$A_{\text{checkout B}} = 0,9999 \times 0,999999 \times 0,9995 \approx \mathbf{99,94\%} > 99,9\%$$
  * Ante una caída de $2\text{ horas}$ del ERP, los mensajes permanecen seguros en SQS (retención de hasta 14 días + DLQ) y el checkout continúa operando al **$99,94\%$**.
  * **RPO y RTO (A y B):** RDS Multi-AZ ofrece *failover* automático en **$60\text{–}120\text{ segundos}$** ($\text{RTO} \ll 30\text{ min}$) con replicación síncrona ($\text{RPO} = 0$ ante caída de AZ) y *Point-in-Time Recovery (PITR)* cada $5\text{ min}$ ($\text{RPO} \le 5\text{ min} \le 15\text{ min}$).
  * **Seguridad (A y B):** BD y cómputo en subredes privadas, cifrado KMS en reposo (RDS/EBS/S3/SQS) y TLS en tránsito, IAM de mínimo privilegio por servicio.

---

### 2.4 Comparación Justa (Slide 9)

| Aspecto | Alternativa A: Rehost | Alternativa B: Modernización Selectiva |
| :--- | :--- | :--- |
| **Misma demanda** | $180.000$ pedidos/mes ($1,8\text{ M}$ req/mes) | $180.000$ pedidos/mes ($1,8\text{ M}$ req/mes) |
| **Aplicación** | $2$ VMs base $+ 2$ VMs en pico ($60\text{ h}$) | $2$ tareas Catálogo + $2$ Pedidos; $+2$ Catálogo en pico ($60\text{ h}$) |
| **Persistencia** | RDS PostgreSQL Multi-AZ ($250\text{ GB}$) + S3 ($400\text{ GB}$) | RDS PostgreSQL Multi-AZ ($250\text{ GB}$) + S3 ($400\text{ GB}$) |
| **Integración** | Desde el monolito (síncrona por defecto; requiere ajuste SQS) | Cola SQS + Worker separado con reintentos e idempotencia |
| **Disponibilidad** | $2$ zonas de disponibilidad (falla si ERP cae sin ajuste) | $2$ zonas de disponibilidad ($99,94\%$ en checkout aun con ERP caído) |
| **Cambio independiente** | Bajo (despliegue monolítico único) | Mayor, si los límites, esquemas y contratos son reales |

* **¿Qué riesgo funcional y atributo de calidad mejoran el Worker y la Cola en B?**
  Eliminan el **acoplamiento temporal** en el checkout ante caídas o lentitud del ERP/Notificaciones (mejorando **Disponibilidad** y **Confiabilidad**), absorben picos mediante *buffering* (**Escalabilidad** / control de *backpressure*) y permiten aislar fallos sin perder pedidos mediante **Outbox + SQS + DLQ + Idempotencia**.

---

## 3. Paso 3: Presupuesto Mensual Reproducible y FinOps

### 3.1 Parámetros de Estimación (Reglas de Calculadora)
* **Herramienta:** AWS Pricing Calculator (`calculator.aws`) + líneas manuales documentadas con tarifas oficiales públicas.
* **Región:** `us-east-1` (US East — N. Virginia).
* **Moneda:** USD (Dólar estadounidense).
* **Fecha de cotización:** 16 de noviembre de 2026.
* **Modalidad:** Pago por uso (*On-Demand*), **sin Free Tier** ni descuentos por reservas/Savings Plans, mes estándar de **$720\text{ horas}$**.

### 3.2 Desglose de Precios Unitarios y Fórmulas (`us-east-1`)

1. **Cómputo base + pico:**
   * **A (EC2 `t3.medium` Linux, 2 vCPU / 4 GiB — USD 0,0416/hora):**
     * Base: $2\text{ VMs} \times 720\text{ h} \times 0,0416 = \text{USD } 59,90$
     * Pico: $2\text{ VMs} \times 60\text{ h} \times 0,0416 = \text{USD } 4,99$
     * **Subtotal Cómputo A = USD 64,89/mes**
   * **B (ECS con AWS Fargate Linux/x86 — USD 0,04048/vCPU-h + USD 0,004445/GB-h):**
     * Tarifa por tarea ($1\text{ vCPU} / 2\text{ GiB}$): $(1 \times 0,04048) + (2 \times 0,004445) = \text{USD } 0,04937/\text{h}$
     * Catálogo base: $2 \times 720 \times 0,04937 = \text{USD } 71,09$
     * Pedidos base: $2 \times 720 \times 0,04937 = \text{USD } 71,09$
     * Catálogo pico: $2 \times 60 \times 0,04937 = \text{USD } 5,92$
     * **Subtotal Cómputo App B = USD 148,10/mes** *(el Worker se cotiza en su rubro)*.

2. **Base de datos + respaldo (igual en A y B para comparación justa):**
   * **Amazon RDS for PostgreSQL `db.t3.medium` Multi-AZ** ($2 \times \text{USD } 0,072/\text{h} = \text{USD } 0,144/\text{h}$):
     * Cómputo Multi-AZ: $720 \times 0,144 = \text{USD } 103,68$
     * Almacenamiento gp3 Multi-AZ: $250\text{ GB} \times 2 \times \text{USD } 0,115/\text{GB-mes} = \text{USD } 57,50$
     * Respaldos adicionales (más allá del 100% incluido gratis, $250\text{ GB}$ para retención/PITR a $\text{USD } 0,095/\text{GB-mes}$): $250 \times 0,095 = \text{USD } 23,75$
     * **Subtotal BD + respaldo = USD 184,93/mes**

3. **Discos y objetos:**
   * **EBS gp3 en A** ($\text{USD } 0,08/\text{GB-mes}$): $2 \times 40\text{ GB} \times 0,08 = \text{USD } 6,40$ (base) $+ 2 \times 40\text{ GB} \times 0,08 \times \frac{60}{720} = \text{USD } 0,53$ (pico) $= \text{USD } 6,93/\text{mes}$.
   * **Almacenamiento efímero Fargate en B:** $20\text{ GB}$ incluidos sin cargo por tarea $= \text{USD } 0,00/\text{mes}$.
   * **Amazon S3 Standard (A y B):** $400\text{ GB} \times 0,023 = \text{USD } 9,20$ + operaciones ($1.000.000\text{ GET} \times \frac{0,0004}{1.000} = \$0,40$; $200.000\text{ PUT} \times \frac{0,005}{1.000} = \$1,00$) $= \text{USD } 10,60/\text{mes}$.
   * **Subtotal Discos y objetos:** **A = USD 17,53/mes** | **B = USD 10,60/mes**.

4. **Balanceador + redes (A y B — 2 AZ + conexión híbrida):**
   * **Application Load Balancer (ALB):** $720\text{ h} \times 0,0225 = \$16,20$ + LCU ($2\text{ LCU/h promedio} \times 720\text{ h} \times 0,008 = \$11,52$) $= \text{USD } 27,72/\text{mes}$.
   * **2 NAT Gateways (1 por AZ, sin SPOF):** $2 \times 720\text{ h} \times 0,045 = \$64,80$ + 2 IPv4 públicas ($2 \times 720 \times 0,005 = \$7,20$) + procesamiento $100\text{ GB}$ ($100 \times 0,045 = \$4,50$) $= \text{USD } 76,50/\text{mes}$. *(El tráfico a S3 usa VPC Gateway Endpoint gratuito, evitando pasar $400\text{ GB}$ por el NAT).*
   * **AWS Site-to-Site VPN al ERP on-premises:** $720\text{ h} \times 0,05 = \$36,00$ + 1 IPv4 ($720 \times 0,005 = \$3,60$) $= \text{USD } 39,60/\text{mes}$.
   * **Subtotal Balanceador + redes = USD 143,82/mes**.

5. **Transferencia a Internet / Salida externa (A y B — sin duplicar tráfico NAT/egreso):**
   * Salida hacia usuarios: $800\text{ GB} \times 0,09 = \text{USD } 72,00$
   * Salida privada hacia servicios externos: $100\text{ GB} \times 0,09 = \text{USD } 9,00$
   * **Subtotal Transferencia = USD 81,00/mes**.

6. **Logs / monitoreo (A y B — Amazon CloudWatch):**
   * Ingesta ($60\text{ GB} \times 0,50$) $= \text{USD } 30,00$
   * Almacenamiento retenido ($60\text{ GB} \times 0,03$) $= \text{USD } 1,80$
   * Alarmas y métricas ($10\text{ alarmas} \times 0,10 = \$1,00$ + $\sim 16\text{ métricas custom} \times 0,30 \approx \$5,00$) $= \text{USD } 6,00$
   * **Subtotal Logs / monitoreo = USD 37,80/mes**.

7. **Worker + mensajería (exclusivo de B, más ajuste en A):**
   * **Worker B (Fargate $0,5\text{ vCPU} / 1\text{ GiB}$):** $(0,5 \times 0,04048 + 1 \times 0,004445) = 0,024685/\text{h} \times 720\text{ h} = \text{USD } 17,77/\text{mes}$.
   * **Cola Amazon SQS Standard (B):** $500.000$ ops base $+ 20\%$ margen de reintentos $= 600.000$ mensajes $\times 3$ acciones API (*Send + Receive + Delete*) $= 1.800.000\text{ requests/mes}$ a $\text{USD } 0,40/\text{millón} = \$0,72$ (+ $\$0,08$ estimado DLQ/polling vacío) $= \text{USD } 0,80/\text{mes}$.
   * **Subtotal Worker + mensajería B = USD 18,57/mes**.
   * *Ajuste obligatorio para A:* Agregar SQS ($\text{USD } 0,80/\text{mes}$) + esfuerzo de desarrollo para desacople asíncrono en el monolito.

### 3.3 Tabla Comparativa de Presupuestos y FinOps (`us-east-1`, USD, Noviembre 2026)

| Costo mensual (USD) | Alternativa A: Rehost (Base) | Alternativa B: Selectiva |
| :--- | :---: | :---: |
| Cómputo base + pico | $64,89$ | $148,10$ |
| Base de datos + respaldo | $184,93$ | $184,93$ |
| Discos y objetos | $17,53$ | $10,60$ |
| Balanceador + redes | $143,82$ | $143,82$ |
| Transferencia a Internet | $81,00$ | $81,00$ |
| Logs / monitoreo | $37,80$ | $37,80$ |
| Worker + mensajería | — *(requiere ajuste $+0,80$)* | $18,57$ |
| **TOTAL por mes** | **USD 529,97** *(USD 530,77 ajustada)* | **USD 624,82** |
| **TOTAL por 12 meses** | **USD 6.359,64** | **USD 7.497,84** |
| **Costo unitario (USD / 1.000 pedidos)** | **USD 2,94** | **USD 3,47** |

* **Cálculo del Costo Unitario ($180.000$ pedidos/mes):**
  $$\text{A: } \frac{529,97}{180.000} \times 1.000 = \mathbf{USD\ 2,94 / 1.000\text{ pedidos}} \qquad \text{B: } \frac{624,82}{180.000} \times 1.000 = \mathbf{USD\ 3,47 / 1.000\text{ pedidos}}$$
* **¿Qué quedó fuera del precio cloud (TCO)?** Licencias de software/APM de terceros, horas de ingeniería para refactorización/migración, capacitación del equipo en ECS/SQS y costos de **doble ejecución** durante las 4–8 semanas de convivencia con el datacenter.

---

## 4. Paso 4: Escenarios de Cambio de Demanda (Sensibilidad)

* **Escenario 2 — Picos más largos ($180\text{ h}$ en lugar de $60\text{ h}$, es decir $+120\text{ h}$ de pico sin tocar la base):**
  * **En A:** $2\text{ VMs} \times 120\text{ h extra} \times 0,0416 = +\$9,98$ de cómputo (+ ajuste de disco temporal $\$1,07$) $\approx +\mathbf{USD\ 11,05/\text{mes}}$ ($+\mathbf{2,08\%}$ sobre el total de A $\rightarrow \text{USD } 541,02/\text{mes}$).
  * **En B:** $2\text{ tareas Catálogo} \times 120\text{ h extra} \times 0,04937 = +\mathbf{USD\ 11,85/\text{mes}}$ ($+\mathbf{1,90\%}$ sobre el total de B $\rightarrow \text{USD } 636,67/\text{mes}$).

* **Escenario 1 — El negocio crece $\times 2$ ($360.000$ pedidos, $3,6\text{ M}$ peticiones, $1.600\text{ GB}$ transferencia, $1\text{ M}$ ops cola):**
  * **Hipótesis de escalamiento:** Duplicar pedidos **no** duplica linealmente toda la factura. Permanecen fijos en el corto plazo la VPN, los 2 NAT Gateways, la base del ALB y el almacenamiento inicial. Escalan proporcionalmente la transferencia a usuarios ($800 \rightarrow 1.600\text{ GB}$: $+\$72,00$), operaciones SQS/S3 ($+\$0,80\text{–}\$1,50$), LCU de ALB ($+\$6,00$) y logs ($+\$15,00\text{–}\$30,00$). En cómputo: **A** debe duplicar el monolito completo ($4$ VMs base en lugar de $2$: $+\$59,90$ EC2 $+\$6,40$ EBS $= +\$66,30$); **B** puede duplicar solo Catálogo que concentra $\sim 80\%$ de lecturas ($+\$71,09$, o mitigarlo con caché) y sumar solo $+1$ tarea de Pedidos ($+\$35,55$), validando la hipótesis con pruebas de carga.
  * **¿Cuál acompaña mejor el crecimiento sin gastar de más el resto del mes?** **Alternativa B**, porque Fargate escala en segundos únicamente las tareas de Catálogo sin obligar a sobredimensionar CPU/RAM para Pedidos o Worker ni redesplegar el core de ventas.

---

## 5. Paso 5: Respuesta al Incidente (Martes, 10:00)

*Situación: A las 10:00 cae una Zona de Disponibilidad (AZ1). Veinte minutos después (10:20), el ERP local queda fuera de servicio durante 2 horas. Hay pedidos en curso y notificaciones pendientes.*

1. **Recorrido de un pedido en A y en B (¿Qué sigue funcionando?):**
   * **10:00 (Cae AZ1):** Tanto en A como en B, el ALB detecta el fallo mediante *health checks* y deriva el $100\%$ del tráfico a la AZ2. Si el primario de RDS estaba en AZ1, ejecuta *failover* automático hacia el *standby* en AZ2 ($60\text{–}120\text{ s}$); las transacciones en vuelo reciben error transitorio (el cliente reintenta) y la app sigue operando en AZ2 gracias a que existe un **NAT Gateway dedicado en AZ2**.
   * **10:20 (Cae el ERP por 2 horas):**
     * **En A (sin cola):** Si la llamada al ERP es síncrona, **el checkout colapsa durante 2 horas** (se acumulan *timeouts*, se saturan hilos y se pierden ventas).
     * **En B:** El servicio *Pedidos* confirma la compra en RDS Multi-AZ y guarda el evento en la tabla **Outbox** dentro de la misma transacción local. **El checkout sigue funcionando normalmente.**
2. **¿Dónde quedan las operaciones pendientes mientras el ERP no responde?**
   * Quedan persistidas en la tabla **Outbox** (si aún no fueron publicadas) y principalmente en la cola **Amazon SQS** (con retención durable de 4 a 14 días). El *Worker* intenta entregar al *Adaptador ERP*; al fallar, el mensaje reaparece tras el *Visibility Timeout* con *exponential backoff*.
3. **¿Cómo se evitan pérdidas, duplicaciones y reintentos indefinidos?**
   * **Sin pérdidas:** Patrón *Transactional Outbox* (elimina el *dual write*) + cola durable SQS + **Dead Letter Queue (DLQ)**.
   * **Sin duplicaciones:** Clave de idempotencia (`orderId` / `eventId`) en el Adaptador ERP y tabla **Inbox (`processed_events`)** en el consumidor.
   * **Sin reintentos indefinidos:** `MaxReceiveCount` en SQS (ej. $5$ intentos con *exponential backoff + jitter*) para derivar fallos irrecuperables a la DLQ y disparar alarma en CloudWatch (o usar *Circuit Breaker* para pausar el consumo mientras el ERP está caído 2 h y no agotar reintentos prematuramente).
4. **¿Qué hace falta probar para sostener $\text{RTO} \le 30\text{ min}$ y $\text{RPO} \le 15\text{ min}$?**
   * *Game Day* desconectando una AZ para medir el tiempo real de conmutación de RDS y recuperación del pool de conexiones.
   * Prueba de restauración de *snapshot*/PITR de RDS verificando que levantamiento + reconfiguración tome $\le 30\text{ min}$ y el punto recuperable sea $\le 15\text{ min}$.
   * Simulación de caída de $2\text{ h}$ del ERP verificando drenaje ordenado de SQS y cero órdenes duplicadas al restablecerse.

---

## 6. Paso 6: Decisión Final en Formato ADR de 1 Página

### ADR-001 — Estrategia de migración Cloud para VentaSur

* **Decisión:** Elegimos la **Alternativa B (Modernización Selectiva)** para iniciar la migración de VentaSur mediante despliegue en olas para cumplir el hito de **3 meses** (Fase 1: Proxy/Rehost + RDS Multi-AZ en semanas 1–8; Fase 2: Extracción de Catálogo y Cola SQS/Worker para ERP/Notificaciones en semanas 9–12).
* **Contexto y alternativas:** VentaSur debe abandonar su datacenter sin detener el checkout en $3\text{ meses}$ ($180.000$ pedidos/mes, $1,8\text{ M}$ req/mes), garantizando disponibilidad $\ge 99,9\%$ en $2$ AZ, $\text{RPO} \le 15\text{ min}$, $\text{RTO} \le 30\text{ min}$, tolerancia a caídas de $2\text{ h}$ del ERP y evolución independiente de Catálogo. Se evaluaron **A (Rehost puro)** y **B (Modernización selectiva con ECS Fargate + SQS + Worker)**. Se descartó A en su forma pura porque **viola las reglas no negociables** de tolerancia a caídas del ERP y evolución independiente.
* **Evidencia económica (`us-east-1`, Nov 2026, On-Demand sin Free Tier):**
  * **A (Base):** $\text{USD } 529,97/\text{mes}$ ($\text{USD } 6.359,64/\text{año}$) $\rightarrow$ $\text{USD } 2,94 / 1.000\text{ pedidos}$.
  * **B (Selectiva):** $\text{USD } 624,82/\text{mes}$ ($\text{USD } 7.497,84/\text{año}$) $\rightarrow$ $\text{USD } 3,47 / 1.000\text{ pedidos}$.
  * **Sensibilidad:** Con picos de $180\text{ h}$, B solo sube $+1,90\%$ ($+\text{USD } 11,85/\text{mes}$). La diferencia de B sobre A es de **$\text{USD } 94,85/\text{mes}$** ($+17,9\%$, apenas $\text{USD } 0,53$ adicionales cada $1.000$ pedidos), costo marginal justificado por el cumplimiento estricto de los atributos de calidad.
* **Compromisos (*Trade-offs*):**
  1. *Costo mensual vs. Resiliencia e Independencia:* Se acepta pagar $\text{USD } 94,85/\text{mes}$ adicionales por Fargate + SQS a cambio de aislar el checkout de caídas de $2\text{ h}$ del ERP y desplegar Catálogo independientemente.
  2. *Simplicidad operativa vs. Elasticidad y Modularidad:* Fargate + SQS + Outbox añaden complejidad distribuida (contratos, trazas distribuidas, consistencia eventual en ERP/Notificaciones) frente al monolito en EC2, pero eliminan la administración de SO de las VMs y preparan la plataforma para crecer $\times 2$.
* **Riesgos, mitigaciones y validación:**
  * *Riesgo 1 (Plazo de 3 meses / curva de aprendizaje en contenedores):* Mitigado mediante despliegue por olas (*Strangler Fig*), usando inicialmente una única RDS Multi-AZ con esquemas separados y **ECS/Fargate** (evitando EKS). Validación mediante pruebas de carga y *Gates* por ola.
  * *Riesgo 2 (Mensajes duplicados o pérdida ante caída del ERP):* Mitigado con **Transactional Outbox** en Pedidos, clave de idempotencia (**Inbox**) en el Adaptador ERP y **DLQ** con alarmas en CloudWatch. Validación mediante *Game Day* simulando caída de AZ y de $2\text{ h}$ del ERP.
* **Qué resultado de una prueba nos haría cambiar de opinión:** Si en el piloto de las semanas 4–6 el equipo no logra estabilizar el pipeline ni la operación de ECS+SQS a tiempo para el hito de 3 meses, se ejecutaría temporalmente **A + ajuste mínimo de cola SQS/Worker** en el mes 3, retomando la extracción hacia B en la ola siguiente.

---

## 7. Checklist de Completitud del Paquete de Entrega (Slide 20)

* **Dos diagramas de despliegue (A y B):** Incluidos con nodos, artefactos, subredes públicas/privadas, 2 AZ, protocolos y conexión VPN al ERP.
* **Dos enfoques completos:** Enfoque de Migración a Cloud (Sección 5) y Enfoque de Modernización Incremental / Microservicios (Secciones 4, 6 y 8).
* **Dos presupuestos reproducibles + tabla comparativa:** Región `us-east-1`, fecha `16/11/2026`, moneda `USD`, On-Demand sin Free Tier, con desglose de red privada (NAT/VPN), transferencia, backups, observabilidad y FinOps unitario.
* **Escenarios de crecimiento (Escenario 1 y 2):** Recalculados con variación porcentual e hipótesis explícitas.
* **Respuesta al incidente (Martes 10:00) y ADR de 1 página:** Completos y verificados contra todas las reglas no negociables.
