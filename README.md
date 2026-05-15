# Salesforce SPIFF System API (SAPI)

A MuleSoft System API that exposes the **Salesforce SPIFF** Incentive Compensation Management platform over a unified REST interface. The application abstracts SPIFF's three native API domains (Import, Object, and Reporting) and their two distinct authentication schemes (HMAC-SHA256 and OAuth 2.0 Client Credentials) behind a single, consistent contract that downstream Process and Experience APIs can consume.

---

## Overview

| Attribute | Value |
|---|---|
| Project Type | MuleSoft Application (System API) |
| Layer | System API (3-layer API-led architecture) |
| Mule Runtime | `4.9.0` |
| Java Specification | `17` |
| Packaging | `mule-application` |
| API Spec | RAML 1.0 (`src/main/resources/api/salesforce-spiff-sapi.raml`) |
| Base Path | `/api` |
| Default Port | `8081` |
| Deployment Target | CloudHub 2.0 |

---

## Supported APIs and Operations

The SAPI fronts the following SPIFF API domains and operations:

| API Domain | Auth Method | HTTP Method | Endpoint |
|---|---|---|---|
| **Import API** | HMAC-SHA256 | `GET` | `/imports` |
| **Import API** | HMAC-SHA256 | `POST` | `/imports` |
| **Import API** | HMAC-SHA256 | `POST` | `/imports/test` |
| **Import API** | HMAC-SHA256 | `GET` | `/imports/{importId}` |
| **Object API** | HMAC-SHA256 | `GET` | `/objects` |
| **Object API** | HMAC-SHA256 | `POST` | `/objects` |
| **Object API** | HMAC-SHA256 | `GET` | `/objects/{objectId}` |
| **Object API** | HMAC-SHA256 | `PUT` | `/objects/{objectId}` |
| **Object API** | HMAC-SHA256 | `DELETE` | `/objects/{objectId}` |
| **Reporting API** | OAuth 2.0 (Client Credentials) | `GET` | `/reports` |
| **Reporting API** | OAuth 2.0 (Client Credentials) | `POST` | `/reports/{reportId}/exports` |
| **Reporting API** | OAuth 2.0 (Client Credentials) | `GET` | `/reports/{reportId}/exports/{exportId}` |
| **Reporting API** | OAuth 2.0 (Client Credentials) | `GET` | `/reports/{reportId}/exports/{exportId}/download` |

**Total: 13 operations**

---

## Project Structure

```
salesforce-spiff-sapi/
├── pom.xml
├── mule-artifact.json
├── exchange-docs/
│   └── home.md
└── src/
    └── main/
        ├── mule/
        │   ├── global.xml                              # Global element configurations
        │   ├── salesforce-spiff-sapi.xml               # APIkit router & main flows
        │   ├── common/
        │   │   └── common-error-handler.xml            # Global error handler
        │   └── implementation/
        │       ├── import-implementation.xml           # Import API flows + HMAC sub-flow
        │       ├── object-implementation.xml           # Object API flows
        │       └── reporting-implementation.xml        # Reporting API flows + OAuth token sub-flow
        └── resources/
            ├── api/
            │   └── salesforce-spiff-sapi.raml          # API contract
            └── config/
                ├── local-properties.yaml               # Local environment properties
                ├── dev-properties.yaml                 # Dev environment properties
                └── secure/
                    ├── local-secure-properties.yaml    # Encrypted local secrets
                    └── dev-secure-properties.yaml      # Encrypted dev secrets
```

---

## Requirements

- **Mule Runtime**: `4.9.0`
- **Java**: `17`
- **Maven**: `3.8+`
- **Anypoint Studio**: `7.x` (recommended for development)
- **SPIFF credentials**:
  - HMAC secret key (Import & Object APIs)
  - OAuth 2.0 client credentials — `client_id` and `client_secret` (Reporting API)

---

## Key Dependencies

| Dependency | Version |
|---|---|
| `mule-http-connector` | `1.10.3` |
| `mule-sockets-connector` | `1.2.5` |
| `mule-apikit-module` | `1.11.2` |
| `mule-secure-configuration-property-module` | `1.2.7` |
| `mule-java-module` | `1.2.16` |
| `mule-cryptography-module` | `2.1.0` |
| `mule-objectstore-connector` | `1.2.5` |
| `munit-runner` / `munit-tools` | `3.3.0` |

---

## Authentication Architecture

This SAPI handles SPIFF's two distinct authentication schemes internally so callers can interact with all SPIFF domains uniformly.

### HMAC-SHA256 (Import & Object APIs)

For every outbound call to SPIFF's `external_data` endpoints, a signature is generated using a reusable sub-flow `generate-hmac-signature-subflow` (see `import-implementation.xml`):

1. The current epoch timestamp (seconds) is captured.
2. The signing payload is built as `<timestamp>.` (the trailing dot is required by SPIFF).
3. An HMAC-SHA256 digest is computed using the secret key `spiff.hmac.secretKey` (resolved from secure properties).
4. The hex-encoded digest is sent as the `Signature` HTTP header in the format `t=<timestamp>,v1=<digest>`.

### OAuth 2.0 — Client Credentials (Reporting API)

The Reporting API uses bearer-token authentication. The flow is handled by two sub-flows in `reporting-implementation.xml`:

- `obtain-oauth-token-subflow` — looks up a cached token in the Object Store.
- `request-new-oauth-token-subflow` — if no cached token is found, requests a fresh token from `${spiff.oauth.tokenUrl}` using `client_credentials` grant and caches it.

Tokens are cached in an in-memory Object Store named `spiff_token_store` with a TTL of **600 seconds** (10 minutes) and a max of one entry, minimizing redundant token requests.

---

## Configuration

### Environment Selection

The active environment is controlled by the global property `env` defined in `global.xml`:

```xml
<global-property name="env" value="local" doc:name="Environment"/>
<configuration-properties file="config/${env}-properties.yaml" doc:name="Configuration properties"/>
```

Override at runtime with `-Denv=dev` (or another supported environment).

### Property Files

Configuration is split by environment and sensitivity:

| File | Purpose |
|---|---|
| `src/main/resources/config/local-properties.yaml` | Non-sensitive properties for local runs |
| `src/main/resources/config/dev-properties.yaml` | Non-sensitive properties for the Dev CloudHub environment |
| `src/main/resources/config/secure/local-secure-properties.yaml` | Encrypted secrets for local runs |
| `src/main/resources/config/secure/dev-secure-properties.yaml` | Encrypted secrets for the Dev CloudHub environment |

> All values in YAML are strings (including numerics such as `port: "8081"`), per project convention.

### Property Reference

| Property | Description | Example |
|---|---|---|
| `http.host` | HTTP listener bind host | `0.0.0.0` |
| `http.port` | HTTP listener port | `8081` |
| `http.basePath` | API base path | `/api` |
| `spiff.subdomain` | SPIFF tenant subdomain (`us1`, `eu1`, …) | `us1` |
| `spiff.companyId` | SPIFF company UUID | `725986a4-3b03-41ab-…` |
| `spiff.hmac.secretKey` | **(secure)** HMAC signing secret | — |
| `spiff.hmac.baseUrl` | SPIFF `external_data` base URL | `https://us1.spiff.com/api/external_data` |
| `spiff.oauth.clientId` | OAuth client id | `401be8519f4caefc` |
| `spiff.oauth.clientSecret` | **(secure)** OAuth client secret | — |
| `spiff.oauth.tokenUrl` | OAuth token endpoint | `https://us1.spiff.com/api/v1/oauth2/token` |
| `spiff.oauth.audience` | OAuth audience | `https://us1.spiff.com/api/v1` |
| `spiff.oauth.baseUrl` | SPIFF Reporting API base URL | `https://us1.spiff.com/api/v1` |
| `spiff.request.connectionTimeout` | Connection timeout (ms) | `30000` |
| `spiff.request.responseTimeout` | Response timeout (ms) | `30000` |

### Secure Properties

The following properties are encrypted using the Mule Secure Configuration Property module (`Blowfish`):

- `spiff.hmac.secretKey`
- `spiff.oauth.clientId`
- `spiff.oauth.clientSecret`

They are declared in `mule-artifact.json` and decrypted at runtime using the `secureKey` system property:

```bash
-DsecureKey=<your-secure-key>
```

> Credentials are **never** hardcoded in XML and **never** committed to source control. Only encrypted ciphertext is stored in `*-secure-properties.yaml` files.

---

## Error Handling

A single global error handler (`global-error-handler` in `common/common-error-handler.xml`) is referenced by every flow. It maps Mule/HTTP/APIkit errors to a consistent JSON error envelope:

```json
{
  "error": "<error_code>",
  "message": "<human-readable message>",
  "statusCode": <http_status>
}
```

| Error Type | HTTP Status | Code |
|---|---|---|
| `APIKIT:BAD_REQUEST`, `HTTP:BAD_REQUEST` | 400 | `BAD_REQUEST` |
| `HTTP:UNAUTHORIZED` | 401 | `UNAUTHORIZED` |
| `HTTP:FORBIDDEN` | 403 | `FORBIDDEN` |
| `APIKIT:NOT_FOUND`, `HTTP:NOT_FOUND` | 404 | `NOT_FOUND` |
| `APIKIT:METHOD_NOT_ALLOWED` | 405 | `METHOD_NOT_ALLOWED` |
| `APIKIT:NOT_ACCEPTABLE` | 406 | `NOT_ACCEPTABLE` |
| `APIKIT:UNSUPPORTED_MEDIA_TYPE` | 415 | `UNSUPPORTED_MEDIA_TYPE` |
| `HTTP:TOO_MANY_REQUESTS` | 429 | `RATE_LIMIT_EXCEEDED` |
| `HTTP:TIMEOUT` | 504 | `GATEWAY_TIMEOUT` |
| `HTTP:CONNECTIVITY` | 503 | `SERVICE_UNAVAILABLE` |
| `ANY` (catch-all) | 500 | `INTERNAL_SERVER_ERROR` |

---

## Build and Run

### Build

```bash
mvn clean package
```

The packaged artifact will be produced at `target/salesforce-spiff-sapi-1.0.0-SNAPSHOT-mule-application.jar`.

### Run Locally (Anypoint Studio)

1. Import the project into Anypoint Studio as an existing Mule project.
2. Open the run configuration and add the following VM arguments:
   ```
   -Denv=local
   -DsecureKey=<your-secure-key>
   ```
3. Run `salesforce-spiff-sapi.xml`.
4. The API will be available at `http://localhost:8081/api`.
5. APIkit Console: `http://localhost:8081/console`.

### Run Locally (Mule Standalone / Command Line)

```bash
mvn clean package
mvn mule:run -Denv=local -DsecureKey=<your-secure-key>
```

### Deploy to CloudHub 2.0

The `pom.xml` already includes a `cloudhub2Deployment` section. Provide deployment-time properties via Maven:

```bash
mvn clean deploy -DmuleDeploy \
  -Dmule.env=dev \
  -Dmule.target=<cloudhub-target> \
  -Danypoint.username=<user> \
  -Danypoint.password=<password> \
  -Denv=dev \
  -DsecureKey=<secure-key> \
  -Dspiff.hmac.secretKey=<encrypted-or-plain-value> \
  -Dspiff.oauth.clientId=<encrypted-or-plain-value> \
  -Dspiff.oauth.clientSecret=<encrypted-or-plain-value>
```

Application sizing (configurable in `pom.xml`):

- **Replicas**: `1`
- **vCores**: `0.1`

---

## Example Usage

### List All Imports

```bash
curl -X GET http://localhost:8081/api/imports
```

### Create Records (Upsert)

```bash
curl -X POST http://localhost:8081/api/imports \
  -H "Content-Type: application/json" \
  -d '{
    "import_target": "teams",
    "import_action": "upsert",
    "payload": [
      { "external_id": "12345", "name": "Jane Doe", "email": "jane.doe@company.com" }
    ]
  }'
```

### Test HMAC Signature

```bash
curl -X POST http://localhost:8081/api/imports/test \
  -H "Content-Type: application/json" \
  -d '{}'
```

### List All Objects

```bash
curl -X GET http://localhost:8081/api/objects
```

### Create a Custom Object

```bash
curl -X POST http://localhost:8081/api/objects \
  -H "Content-Type: application/json" \
  -d '{
    "label": "Custom Object",
    "label_plural": "Custom Objects",
    "fields": [
      { "name": "email", "data_type": "string", "required": true }
    ]
  }'
```

### List Reports

```bash
curl -X GET http://localhost:8081/api/reports
```

### Request a Report Export

```bash
curl -X POST http://localhost:8081/api/reports/{reportId}/exports \
  -H "Content-Type: application/json" \
  -d '{ "format": "csv" }'
```

### Check Export Status

```bash
curl -X GET http://localhost:8081/api/reports/{reportId}/exports/{exportId}
```

### Download Report CSV

```bash
curl -X GET http://localhost:8081/api/reports/{reportId}/exports/{exportId}/download \
  -o report.csv
```

---

## Testing

MUnit runners and tools (`munit-runner`, `munit-tools` — version `3.3.0`) are configured as test-scope dependencies in `pom.xml`. Test suites should be placed under `src/test/munit/` and supporting resources under `src/test/resources/`.

Run MUnit tests with:

```bash
mvn clean test
```

---

## Version Control (`.gitignore`)

A `.gitignore` file is included at the project root to keep the repository clean of IDE artifacts, build outputs, and other transient files.

```gitignore
# IDE
.vscode/
.idea/
*.iml

# Build
target/

# Test embedded resources
src/test/resources/embedded*

# OS files
.DS_Store
Thumbs.db

# Environment specific
*.bak
*.tmp

# Local environment properties (not committed)
src/main/resources/config/local-properties.yaml
src/main/resources/config/secure/local-secure-properties.yaml

.tooling-project
```

| Pattern | Reason |
|---|---|
| `.vscode/`, `.idea/`, `*.iml` | IDE-specific config (per MuleSoft conventions) |
| `target/` | Maven build output |
| `src/test/resources/embedded*` | Embedded test resources (per MuleSoft conventions) |
| `.DS_Store`, `Thumbs.db` | OS-generated metadata files |
| `*.bak`, `*.tmp` | Local backup / temporary files |
| `src/main/resources/config/local-properties.yaml` | Developer-specific local config (subdomain, company id, ports, etc.) — not shared |
| `src/main/resources/config/secure/local-secure-properties.yaml` | Local encrypted credentials — must never leave the developer's machine |
| `.tooling-project` | Anypoint Studio tooling metadata |

> **Important:** Credentials must **never** be committed. Only encrypted ciphertext belongs in `*-secure-properties.yaml` files, and even those are excluded for the `local` environment so developers do not share their personal credentials by accident. The plaintext `secureKey` used to decrypt secure properties is passed at runtime via `-DsecureKey=...` and is never stored in the repository.

> **Bootstrap tip:** Because `local-properties.yaml` and `local-secure-properties.yaml` are not tracked, new developers should copy them from a template (e.g. `local-properties.yaml.example`) or from a trusted teammate, then populate them with their own values before running the API locally.

---

## Conventions

This project follows the team-wide MuleSoft conventions:

- All global element configurations live in `global.xml`.
- Common error handling lives in `common/common-error-handler.xml`.
- Properties (`host`, `port`, URLs, IDs, etc.) are externalized in YAML files using the `${env}-properties.yaml` naming convention.
- All YAML values are quoted strings.
- The `env` property defaults to `local` in `global.xml`.
- The `configuration-properties` module is wired to `config/${env}-properties.yaml`.
- Credentials are never hardcoded and never committed; only encrypted ciphertext is stored.
- IDE files (`.vscode/`, `.idea/`) and embedded test resources are excluded via `.gitignore`.

---

## Related Components

### Spiff Connector (`spiff-connector`)

A custom Mule connector that provides native, palette-level integration with the SPIFF Import, Object, and Reporting APIs. It encapsulates the HMAC-SHA256 signing and OAuth 2.0 client-credentials token caching that this SAPI currently performs inline via Mule sub-flows — so consuming flows become a single connector operation instead of manual HTTP requests + DataWeave signature generation.

| Attribute | Value |
|---|---|
| Repository / Source path | [`../spiff-connector`](../spiff-connector) |
| README | [`../spiff-connector/README.md`](../spiff-connector/README.md) |
| Maven `groupId` | `com.mulesoft.connectors` |
| Maven `artifactId` | `spiff-connector` |
| Latest version | `1.0.0` |
| Classifier | `mule-plugin` |
| Mule Runtime | `4.9.0` |
| Java Specification | `17` |

#### Build & Install Locally

```bash
cd ../spiff-connector
mvn clean install
```

This compiles the connector and installs it into your local Maven repository (`~/.m2`) so it can be referenced from this SAPI's `pom.xml`.

#### Add as a Dependency

To switch this SAPI from raw HTTP requests to the native connector, add the following to `pom.xml`:

```xml
<dependency>
    <groupId>com.mulesoft.connectors</groupId>
    <artifactId>spiff-connector</artifactId>
    <version>1.0.0</version>
    <classifier>mule-plugin</classifier>
</dependency>
```

After a project refresh, the **SPIFF** module will appear in the Mule Palette in Anypoint Studio and can be dropped into the flows under `src/main/mule/implementation/`, replacing the existing `http:request` + HMAC signature sub-flow blocks.

---

