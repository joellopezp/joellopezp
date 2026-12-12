# Hola, soy Joel López 👋

**Software Engineer · Chapter Lead · Arquitecto .NET** — Lima, Perú 🇵🇪

Llevo más de 15 años construyendo software que mueve operaciones reales: plantas de producción, almacenes, áreas comerciales y servicio técnico. Empecé programando sistemas para redes de salud en la selva peruana y diseñé y construí desde cero un ERP industrial que estuvo en uso más de 10 años. Hoy soy Chapter Lead en el Banco de Crédito del Perú (BCP), donde lidero ~15 ingenieros y ayudo a que los equipos desplieguen software más seguido y con menos fricción.

---

## 🏗️ Lo que he construido

> La mayor parte de mi trabajo es software privado de empresas, así que el código no es público. Abajo cuento qué construí y cómo, y en los repos fijados hay demos y casos de estudio sin datos de clientes.

### CIPTECH GESTIONA: ERP industrial a medida (2014 – 2025)
Arquitecto y desarrollador principal de la plataforma interna de Corporación de Industrias Plásticas (CIPSA), que integra toda la operación:

| Área | Módulos |
|---|---|
| **Comercial** | Artículos, clientes, cotizaciones, órdenes de venta, listas de precios, forecast, objetivos por asesor, oportunidades de negocio |
| **Operaciones** | Abastecimiento, órdenes de compra, declaraciones juradas, análisis de guías y facturas |
| **Producción** | Registro de actividades, inventario interno, requerimientos, reclamos, planificación |
| **Servicio técnico** | Tickets de atención, contratos, informes técnicos, certificados de calibración, capacitaciones (**−35 % en tiempo de respuesta**) |
| **Control interno** | Constancias de entrega, guías de remisión, notas de crédito, caja chica, viáticos |
| **Comunicaciones** | Agendas y citas, publicaciones internas, reuniones |

**Stack:** C# · ASP.NET MVC → microservicios con Web API · SignalR (WebSockets) · Knockout.js · AJAX · SQL Server

### 🏭 Monitoreo de planta en tiempo real con PLCs Siemens
Un worker lee las RPM de las máquinas de impresión industrial desde los PLCs Siemens y las guarda en la base de datos. Con SignalR, la plataforma muestra un **semáforo en vivo** del estado de cada máquina.

👉 Reimplementé esta arquitectura en código abierto, con datos simulados: **[realtime-machine-monitor](https://github.com/joellopezp/realtime-machine-monitor)** (.NET 8 · SignalR · S7 · Docker).

### 📦 WMS para operador logístico
Participé en la construcción de un sistema de gestión de almacenes (WMS) para Loginet, desarrollado desde CIPSA.

### 🖥️ Apps de almacén y planta
- Control de despachos de almacén (Visual Basic)
- Registro de ingresos a almacén en dispositivos móviles (Windows Mobile + C#)
- Módulo de control de producción y codificación e impresión de etiquetas industriales

### 🚀 Chapter Lead en BCP (2025 – actualidad)
- Lidero un chapter de ~15 ingenieros en 5 squads (backend .NET y Java, Power Platform)
- Lidero *Champion DeployGo*, un equipo de 22 Dev y Quality Engineers enfocado en microservicios Java, que automatiza despliegues con **GitHub Actions** y trabaja en mejorar la **Deployment Frequency** (métricas DORA)
- Acompañé migraciones de microservicios de Spring Boot a Quarkus

👉 Demo en código abierto, con datos ficticios, de cómo diseño un microservicio bancario: **[quarkus-bank-transfers](https://github.com/joellopezp/quarkus-bank-transfers)** (Quarkus 3.40 · hexagonal · CQRS · Outbox a Kafka · Microsoft Entra ID · GraalVM nativo).

---

## 🧰 Stack

**Backend:** C# · .NET / .NET Core · ASP.NET MVC · Web API · Java (Spring Boot, Quarkus) · Python (FastAPI, Django, Flask) · Node.js
**Tiempo real:** SignalR · WebSockets · integración con PLCs
**Frontend:** Angular · React · Vue · Knockout.js · Tailwind
**Datos:** SQL Server · Oracle · PostgreSQL · MySQL · MongoDB · Firebase
**DevOps:** GitHub Actions · Azure DevOps · Jenkins · Docker · CI/CD
**Mobile:** Flutter · Android

---

## 📫 Contacto

- LinkedIn: [linkedin.com/in/joel-lopezp](https://www.linkedin.com/in/joel-lopezp/)
