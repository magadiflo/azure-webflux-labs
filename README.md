# ☁️ Azure - WebFlux - Labs

Proyectos prácticos de `Java + Spring WebFlux + Azure`, ejecutados en local, sobre el negocio de una aseguradora
ficticia llamada **Aseguradora**.

## 🎯 Objetivo

Aprender servicios de Azure y programación reactiva construyendo casos parecidos a los del trabajo diario.

## 🗺️ Proyectos

| # | Carpeta             | Tema de negocio                        | Servicio de Azure         | Estado       |
|---|---------------------|----------------------------------------|---------------------------|--------------|
| 1 | `01-blob-storage`   | Documentos de siniestros               | Storage / Blob            | 🚧 En curso  |
| 2 | `02-key-vault`      | Credenciales en un almacén de secretos | Key Vault                 | ⏳ Pendiente |
| 3 | `03-azure-sql`      | Pólizas y pagos                        | Azure SQL                 | ⏳ Pendiente |
| 4 | `04-cosmos-db`      | Historial de siniestros                | Cosmos DB                 | ⏳ Pendiente |
| 5 | `05-service-bus`    | Emisión de póliza y notificación       | Service Bus               | ⏳ Pendiente |
| 6 | `06-functions`      | Procesar un archivo o mensaje          | Functions                 | ⏳ Pendiente |
| 7 | `07-event-hubs`     | Telemetría de vehículos                | Event Hubs                | ⏳ Pendiente |
| 8 | `08-api-management` | Gateway con autenticación y límites    | API Management (concepto) | ⏳ Pendiente |
| 9 | `09-proyecto-final` | Siniestro de punta a punta             | Integración               | ⏳ Pendiente |

## 🧰 Entorno

- Windows 11
- Java 25
- Spring Boot 4.2.1
- Maven
- IntelliJ IDEA
- Docker Desktop

## 📏 Convenciones

- 🔤 Código y pruebas en **inglés**; comentarios y documentación en **español**.
- 🧪 Pruebas con estructura *Given, When, Then* y nombres `should<Resultado>_when<Condición>`.

## 🐳 Docker Compose

Cada proyecto que lo necesite tiene su propio `compose.yaml` en su carpeta.
