# Golden-Oddjobs

Marketplace cloud native que conecta a personas que necesitan una app con quienes pueden construirla. Un solicitante publica su proyecto, un desarrollador lo acepta y lo entrega, y el pago desbloquea la descarga. Cada operación queda registrada en una auditoría.

Proyecto personal y académico de [Gabriel Galarza](https://github.com/NaisuG), desarrollado de principio a fin: arquitectura, backend, frontend, infraestructura y CI/CD.

## Arquitectura

```mermaid
flowchart LR
    SPA["SPA React<br/>Vercel"] --> GW["API Gateway<br/>JWT authorizer"]
    SPA -. "OIDC + PKCE" .-> COG["Cognito"]
    GW -. valida .-> COG

    subgraph APPS["EC2 apps"]
        SOL["ms-solicitudes"]
        USR["ms-usuarios"]
        BFF["BFF de informes"]
    end

    subgraph KAF["EC2 Kafka"]
        PAY["ms-payments"]
        K[("Apache Kafka")]
        CON["3 consumers"]
    end

    GW --> SOL & USR & BFF & PAY
    GW --> AUD["Lambda auditoría"]
    PAY --> K
    SOL --> K
    USR --> K
    BFF --> K
    K --> CON --> LAM["Lambdas<br/>compra · desbloqueo · log"]
    BFF --> SNS["SNS → 2 SQS"] --> REP["Lambdas<br/>registro · informe por correo"]
    LAM --> PG[("PostgreSQL<br/>Supabase")]
    REP --> PG
    LAM --> DDB[("DynamoDB")]
    AUD --> DDB
```

## En funcionamiento

| Pago aprobado y descarga desbloqueada | Auditoría del flujo |
|---|---|
| ![Solicitud pagada](https://raw.githubusercontent.com/golden-oddjobs/golden-oddjobs-infra/main/docs/evidencias/app-4-pagada.png) | ![Auditoría](https://raw.githubusercontent.com/golden-oddjobs/golden-oddjobs-infra/main/docs/evidencias/app-6-auditoria.png) |

Toda la infraestructura se recrea desde código: 119 recursos, 105 de ellos en AWS, partiendo de una cuenta vacía y sin configuración manual en AWS. La prueba completa, con capturas, tiempos y logs, está en [`golden-oddjobs-infra/docs/evidencias`](https://github.com/golden-oddjobs/golden-oddjobs-infra/blob/main/docs/evidencias/README.md).

## Repositorios

| Repositorio | Responsabilidad | Tecnologías |
|---|---|---|
| [`golden-oddjobs-infra`](https://github.com/golden-oddjobs/golden-oddjobs-infra) | Infraestructura como código | OpenTofu, AWS, GitHub Actions |
| [`ms-goldenoddjobs-bff`](https://github.com/golden-oddjobs/ms-goldenoddjobs-bff) | Informes y documentación del sistema | Java 21, Spring Boot, SNS |
| [`ms-goldenoddjobs-solicitudes`](https://github.com/golden-oddjobs/ms-goldenoddjobs-solicitudes) | Ciclo de vida de las solicitudes | Java 21, Spring Boot, JPA |
| [`ms-goldenoddjobs-usuarios`](https://github.com/golden-oddjobs/ms-goldenoddjobs-usuarios) | Perfiles y roles | Java 21, Spring Boot, Cognito, DynamoDB |
| [`ms-goldenoddjobs-payments`](https://github.com/golden-oddjobs/ms-goldenoddjobs-payments) | Pasarela de pagos simulada | Java 21, Spring Boot, Kafka |
| [`golden-oddjobs-consumers`](https://github.com/golden-oddjobs/golden-oddjobs-consumers) | Kafka y procesamiento de eventos | Node.js, KafkaJS, Docker Compose |
| [`golden-oddjobs-lambdas`](https://github.com/golden-oddjobs/golden-oddjobs-lambdas) | Funciones serverless | Node.js 22, AWS Lambda |
| [`frontend-golden-oddjobs`](https://github.com/golden-oddjobs/frontend-golden-oddjobs) | Interfaz web con un panel por rol | React, Vite, Tailwind CSS |

Cada servicio tiene su propio repositorio y su propio pipeline. La organización permite que compartan los runners self-hosted: uno por EC2, para todos los servicios que se despliegan en ella.

## Decisiones destacadas

- **Eventos idempotentes.** Cada evento lleva un `eventId` único, y repetirlo no duplica compras, registros ni correos.
- **Seguridad en capas.** Cognito autentica, API Gateway valida el JWT y agrega un secreto, y cada servicio autoriza por rol.
- **Despliegue sin claves.** Los runners usan el rol de la instancia, así que GitHub no guarda credenciales de AWS.
- **Auditoría sin `Scan`.** La tabla de DynamoDB está modelada para consultar por día y por usuario con `Query`.

La documentación completa incluye requerimientos, historias de usuario, flujos, diagramas C4 y decisiones de arquitectura: [`ms-goldenoddjobs-bff/docs`](https://github.com/golden-oddjobs/ms-goldenoddjobs-bff/tree/main/docs).

El backend se ejecuta en AWS Academy Learner Lab, con sesiones de 4 horas, por lo que no está disponible de forma permanente.
