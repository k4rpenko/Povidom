# Povidom

[![Last commit](https://img.shields.io/github/last-commit/k4rpenko/Povidom?logo=github)](https://github.com/k4rpenko/Povidom/commits/main)
[![License](https://img.shields.io/github/license/k4rpenko/Povidom)](https://github.com/k4rpenko/Povidom/blob/main/LICENSE)
[![Figma](https://img.shields.io/badge/Figma-Spacegram%20UI-F24E1E?logo=figma&logoColor=white)](https://www.figma.com/design/9AB2n1nmHDC40VpjOpRnaK/Spacegram?node-id=0-1&t=nyJxmrwRSrmDSIEz-1)

![.NET 8](https://img.shields.io/badge/.NET-8-512BD4?logo=dotnet&logoColor=white)
![ASP.NET Core](https://img.shields.io/badge/ASP.NET%20Core-Microservices-512BD4)
![SignalR](https://img.shields.io/badge/SignalR-realtime-512BD4)
![Angular 20](https://img.shields.io/badge/Angular-20-DD0031?logo=angular&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-Java-6DB33F?logo=springboot&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-relational-4169E1?logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-posts%20%26%20chats-47A248?logo=mongodb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-sessions%20%26%20presence-DC382D?logo=redis&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-proxy-009639?logo=nginx&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-compose-2496ED?logo=docker&logoColor=white)

**Povidom** (Spacegram) is a microservices social network and real-time messenger project combining:

- **Speed and privacy inspired by Telegram** — low-latency messaging via SignalR WebSockets, session management, and an instant-feedback UI.
- **Publishing and social interaction inspired by Twitter & Instagram** — create and edit posts, comment, repost, follow profiles, and engage with the community.

## Architecture

Povidom uses a split microservice architecture: an **Angular 20** client, a suite of **ASP.NET Core 8** services (`Identification`, `User`, `Post`, `Chats`, `Admin`) plus a **Spring Boot** module, backed by polyglot persistence (**PostgreSQL** + **MongoDB** + **Redis**).

```mermaid
flowchart LR
    A[Angular Client :4200]

    subgraph B[C# Backend Services]
      B1[Identification :8081]
      B2[User :8083]
      B3[Post :8085]
      B4[Chats SignalR :8087]
      B5[Admin]
    end

    subgraph C[Storage & Infra]
      C1[(PostgreSQL)]
      C2[(MongoDB)]
      C3[(Redis)]
    end

    A -->|REST /api/Auth/*| B1
    A -->|REST /api/GoogleAuthentication/*| B1
    A -->|REST /api/Fleets/*| B2
    A -->|REST /api/AccountSettings/*| B2
    A -->|REST /api/SpacePosts/*| B3
    A -->|WebSocket /message| B4

    B1 --> C1
    B1 --> C3
    B2 --> C1
    B2 --> C2
    B3 --> C1
    B3 --> C2
    B3 --> C3
    B4 --> C1
    B4 --> C2
    B4 --> C3
    B5 --> C1
```

### Integration Status

#### Connected
- **Auth flow**: `Client` → `api/Auth/registration|login` → `Identification` (`AuthController`)
- **Google OAuth**: `Client` → `api/GoogleAuthentication/GoogleAuth` → `Identification` (`GoogleAuthenticationController`)
- **Session check**: `Client` → `api/AccountSettings/SessionsUpdate` → `User` (`AccountSettingsController`)
- **Profile, search & following**: `Client` → `api/Fleets/*` → `User` (`FleetsController`)
- **Posts feed & actions**: `Client` → `api/SpacePosts/*` → `Post` (`SpacePostsController`)
- **Real-time chat**: `Client SignalR` → `https://localhost:8087/message` → `Chats` (`ChatHub`)

#### Known Gaps & In-Progress Items
- **Google OAuth contract mismatch**: frontend expects JSON `{ url }`, while backend returns `Redirect(...)`.
- **`GetMessage` initialization**: in `MessagesComponent`, `this.chat.id` can be empty before chat creation/selection completes.
- **SignalR CORS origin**: `Chats` allows `https://localhost:4200`, while other services use `http://localhost:4200`.
- **JSON casing mismatches**: client expects camelCase (`id`), while several controllers serialize PascalCase (`ID`, `User`, `Users`, `Post`).
- **Unwired endpoints**: routes such as `ChangePassword` exist on the backend without client bindings in `Client/src/app/api`.

#### Connection & Storage Summary
- Client REST calls use the `/api/...` prefix (routed via `nginx.conf` reverse proxy in local/dev setups).
- Sessions use cookie credentials (`withCredentials: true`) with server-side resolution (`SessionService`).
- **PostgreSQL** stores profiles, sessions, and relationships; **MongoDB** stores posts and chat messages; **Redis** tracks sessions and online connections.

## Getting Started

### Frontend (Angular 20)

```bash
cd Client
npm install
npm start
```

### Backend (ASP.NET Core 8)

Add `appsettings.json` and `appsettings.Development.json` to each service under `Server/CSharp/`.

<details>
<summary><strong>Example <code>appsettings.json</code> templates for C# services</strong></summary>

#### AdminServer
```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "AllowedHosts": "*"
}
```

#### Identification (AuthServer)
```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "Npgsql": { "ConnectionString": "" },
  "Redis": { "ConnectionString": "" },
  "Mailhog": {
    "Host": "",
    "Port": 1025,
    "SenderName": "",
    "SenderEmail": "",
    "SenderPassword": ""
  },
  "GoogleAuth": {
    "ClientID": "",
    "ClientSecret": ""
  }
}
```

#### MediaServer
```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "AllowedHosts": "*",
  "Kestrel": {
    "EndpointDefaults": {
      "Protocols": "Http2"
    }
  }
}
```

#### Chats (MessagesServer) & UserServer
```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "Npgsql": { "ConnectionString": "" },
  "Redis": { "ConnectionString": "" },
  "MongoDB": {
    "ConnectionString": "",
    "MongoDbDatabase": "",
    "MongoDbDatabaseChat": ""
  }
}
```

#### PostServer
```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "Npgsql": { "ConnectionString": "" },
  "Redis": { "ConnectionString": "" },
  "Mailhog": {
    "Host": "",
    "Port": 1025,
    "SenderName": "",
    "SenderEmail": "",
    "SenderPassword": ""
  },
  "GoogleAuth": {
    "ClientID": "",
    "ClientSecret": ""
  },
  "MongoDB": {
    "ConnectionString": "",
    "MongoDbDatabase": "",
    "MongoDbDatabaseChat": ""
  }
}
```

</details>

### Backend (Spring Boot)

<details>
<summary><strong>Spring Boot configuration (<code>Server/Spring_Server</code>)</strong></summary>

Create configuration files under `src/main/resources/`:

```text
src/main/resources/
├── application.properties
└── Config/Postgres/hibernate.cfg.xml
```

`application.properties`:
```properties
spring.application.name=server
server.port=8090
```

`hibernate.cfg.xml`:
```xml
<hibernate-configuration>
    <session-factory>
        <property name="hibernate.connection.driver_class">org.postgresql.Driver</property>
        <property name="hibernate.connection.url"></property>
        <property name="hibernate.connection.username"></property>
        <property name="hibernate.connection.password"></property>
        <property name="hibernate.dialect">org.hibernate.dialect.PostgreSQLDialect</property>
        <property name="hibernate.archive.autodetection">class</property>
    </session-factory>
</hibernate-configuration>
```

</details>

### Local HTTPS / gRPC Certificates

<details>
<summary><strong>Generate self-signed OpenSSL certificates (KEY, CSR, CRT, PEM, PFX)</strong></summary>

```bash
# 1. Private key
openssl genpkey -algorithm RSA -out private.key -aes256

# 2. Certificate Signing Request (CSR)
openssl req -new -key private.key -out request.csr

# 3. Self-signed certificate
openssl x509 -req -in request.csr -signkey private.key -out certificate.crt

# 4. Export PEM files
openssl x509 -in certificate.crt -out certificate.pem
openssl rsa -in private.key -out private.pem

# 5. Export PKCS#12 (.pfx)
openssl pkcs12 -export -out keystore.pfx -inkey private.key -in certificate.crt -certfile certificate.crt -passout pass:yourpassword
```

</details>

## License

Licensed under the [Apache License 2.0](LICENSE).
