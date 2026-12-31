# Demo Application

The **DataU Data Processor Demo Application** is a Spring Boot app that integrates the ProxyU Java
SDK and exposes its capabilities through REST endpoints. Use it as a ready-to-run reference for your
own integration.

This page describes the demo application for SDK **4.0.0**. The one for an older SDK can
differ.

## Prerequisites

1. **The demo application** — download the demo application zip from
   [Downloads](java-client/index.md#downloads) and unzip it. It tracks the SDK version, so use the
   zip matching your SDK; earlier releases are listed under
   [previous versions](java-client/index.md#previous-versions).
2. **Docker Desktop** installed and running — <https://www.docker.com/products/docker-desktop>.
3. **Certificates**, in `src/main/resources/tls/prod/`:
    - `proxyu0.key` — your private key
    - `proxyu0.crt` — your certificate
    - `root.crt` — the DataU root certificate, already included

!!! warning "Keep your private key private"
    Never commit or share `proxyu0.key`. The jar and the Docker image you build contain it, so don't share
    those either.

## Project structure

```text
demo/
├── Dockerfile                    # Docker image definition
├── docker-compose.yml            # Runs the app in Docker
├── lib/                          # The SDK jar, already included
├── src/main/java/com/example/demo/
│   ├── DemoApplication.java      # Main Spring Boot app
│   ├── DemoController.java       # REST API endpoints
│   ├── DemoService.java          # Business logic (ProxyU client wrapper)
│   ├── ClientCallbacks.java      # Handles async responses from ProxyU
│   ├── StorageService.java       # Data persistence (MapDB)
│   └── BeanConfiguration.java    # Spring dependency injection
├── src/main/resources/
│   ├── application.properties    # Configuration
│   └── tls/prod/                 # proxyu0.key, proxyu0.crt, root.crt
└── pom.xml                       # Maven dependencies
```

## Set your ProxyU server

The demo application uses the PROD environment. Before you start it, replace `your-proxyu-host:443` with the
ProxyU server endpoint you got from the support team:

- with Docker, in `docker-compose.yml`
- without Docker, in `src/main/resources/application.properties`

## Quick start

```bash
# Start all services
docker-compose up --build

# Or run in the background
docker-compose up -d --build
```

To run it without Docker, you need Java 17. The first command installs the SDK into your local Maven
repository, and is needed only once:

```bash
./mvnw install:install-file -Dfile=lib/proxyu-java-client-4.0.0.jar
./mvnw package -DskipTests
java -jar target/proxyu-java-client-demo-app-0.0.1-SNAPSHOT.jar
```

## API endpoints

| Endpoint | Returns |
| --- | --- |
| `GET /correlation` | A DashboardU link that correlates your app with a user |
| `GET /correlation/qr` | The same request, as a QR code |
| `GET /permission` | A DashboardU link that requests permission for one data field |
| `GET /permission/qr` | The same request, as a QR code |
| `GET /permission/batch` | A DashboardU link that requests several permissions at once |
| `GET /permission/batch/qr` | The same request, as a QR code |
| `POST /terms` | The result of submitting an example Terms & Conditions document |
| `GET /data-identification-graph` | The data fields you can request, as Graphviz DOT source |

The links open DashboardU, and send the user to `https://google.com` afterwards. Change that with
`REDIRECT_URI` in `DemoController.java`.

The QR codes are PNG images, to be scanned with the DashboardU app. Open the endpoint in a browser, or save
the image with `curl -o qr.png`. Every call creates a new request, so a link and a QR code from two calls
are two separate requests.

### `GET /correlation`

Generate a link that correlates your app with a user's DataU identity.

```bash
curl http://localhost:8080/correlation

# As a QR code
curl -o correlation.png http://localhost:8080/correlation/qr
```

The user opens the link in DashboardU, or scans the QR code. Your app then receives the user's public key
via `ClientCallbacks.onPublicKeyReceived()`, and the demo writes it to the log.

### `GET /permission?subjectPublicKey={url_encoded_key}`

Request permission to access the user's phone number.

```bash
# Replace with the public key from the correlation step, URL-encoded
curl "http://localhost:8080/permission?subjectPublicKey=O5Dus4NUS4Ln%2BKmDUbadoA%2BjbKsEXM%2FWkNJnE6QtoqM%3D"

# As a QR code
curl -o permission.png "http://localhost:8080/permission/qr?subjectPublicKey=O5Dus4NUS4Ln%2BKmDUbadoA%2BjbKsEXM%2FWkNJnE6QtoqM%3D"
```

The user approves or denies in DashboardU. Your app receives the status via
`ClientCallbacks.onGrantedStatusReceived()`.

!!! note "The public key must be URL-encoded"
    It is base64, so it can contain `+`, `/` and `=`. Write them as `%2B`, `%2F` and `%3D`.

### `GET /permission/batch?subjectPublicKey={url_encoded_key}`

Request several permissions behind a single link: the phone number and other text fields from the Data
Identification Graph, up to 100 in total. The user answers them together.

```bash
curl "http://localhost:8080/permission/batch?subjectPublicKey=O5Dus4NUS4Ln%2BKmDUbadoA%2BjbKsEXM%2FWkNJnE6QtoqM%3D"

# As a QR code
curl -o batch.png "http://localhost:8080/permission/batch/qr?subjectPublicKey=O5Dus4NUS4Ln%2BKmDUbadoA%2BjbKsEXM%2FWkNJnE6QtoqM%3D"
```

Your app receives the status of each permission via `ClientCallbacks.onGrantedStatusReceived()`, then
`ClientCallbacks.onPermissionBatchCompleted()` once all are answered or the batch times out. See
[Requesting several permissions at once](java-client/index.md#requesting-several-permissions-at-once).

### `POST /terms`

Submit an example Terms & Conditions document to the DataU platform (recorded on the blockchain system
for transparency over T&Cs referenced in a permission request). It takes no parameters: the demo downloads
a public example page, calculates its SHA3-256 hash and submits both.

```bash
curl -X POST http://localhost:8080/terms
```

**Response:** `SUCCESS`, or `REFUSED:` followed by the reason.

To submit your own document, change `fileUrl` in `DemoController.java`. The permission requests refer to the
document by its hash, so change `TERMS_AND_CONDITIONS_URL` in `DemoService.java` to the same URL.

### `GET /data-identification-graph`

Get all the data fields you can request, as Graphviz DOT source.

```bash
curl http://localhost:8080/data-identification-graph

# As an image, with Graphviz installed
curl http://localhost:8080/data-identification-graph | dot -Tsvg -o data-graph.svg
```

Without Graphviz, paste the output into [GraphvizOnline](https://dreampuf.github.io/GraphvizOnline).

## Application flow — the complete user journey

1. App creates a correlation message → save its `correlationId` for the user
   (e.g. `CorrelationMessage.fromBase64(message.getB64Message()).getCorrelationId()`).
2. User clicks the correlation link, or scans the QR code, and goes to DashboardU.
3. `ProxyUClientCallbacks.onPublicKeyReceived()` fires → save the user's `publicKey` for
   `CorrelationMessage.getCorrelationId()`.
4. App creates a permission request with the user's `publicKey`.
5. User clicks the permission-request link, or scans the QR code, and approves in DashboardU.
6. `ProxyUClientCallbacks.onGrantedStatusReceived()` fires → save the consent status for the user.
7. `ProxyUClientStorage.saveOrUpdateUserData()` fires, or `saveOrUpdateFileUserData()` for a file →
   implement both to save the received data.
8. Later, the user goes to DashboardU to see their shared data.
9. `ProxyUClientStorage.extractUserData()` fires → implement it so the user can retrieve and view
   their data in DashboardU.
10. At some point, the user decides to revoke consent.
11. `ProxyUClientStorage.deleteData()` fires → implement it to remove stored data for the user.

## Understanding the code

### `DemoService.java` — core business logic

```java
@Service
public class DemoService {
    private final ProxyUClient proxyUClient;  // SDK client

    // Generates a correlation message
    public EncodedCorrelationMessage createCorrelationMessage() {
        return proxyUClient.createCorrelationMessage();
    }

    // Generates a permission-request message
    public EncodedPermissionMessage createPermissionRequestMessage(...) {
        return proxyUClient.createPermissionRequestMessage(...);
    }

    // Generates several permission requests behind one link
    public EncodedPermissionMessageBatch createPermissionBatchRequest(...) {
        return proxyUClient.createPermissionBatchRequest(...);
    }
}
```

### `ClientCallbacks.java` — async response handlers

```java
public class ClientCallbacks implements ProxyUClientCallbacks {

    // Called when the user completes the correlation
    @Override
    public void onPublicKeyReceived(String b64PublicKey, CorrelationMessage correlationMessage) {
        // TODO: save b64PublicKey for the user with correlationMessage.getCorrelationId()
    }

    // Called when the user approves/denies the permission request
    @Override
    public void onGrantedStatusReceived(boolean granted, PermissionMessage permissionMessage) {
        // TODO: save the consent status for permissionMessage.getDataId()
    }

    // Called when every request of a batch is answered, or the batch timed out
    @Override
    public void onPermissionBatchCompleted(String batchId) {
        // TODO: mark the batch as done
    }
}
```

### `StorageService.java` — data persistence

Uses **MapDB** (an embedded, pure-Java key-value database) as an example to store received user data,
organised by *subject → process → data UUID*. Received files are saved in the `data` folder.

With Docker, the data is kept inside the container, so `docker-compose down` deletes it.

## Configuration

Override these in `docker-compose.yml` or via the `-e` flag:

| Variable | Value in `docker-compose.yml` | Description |
| --- | --- | --- |
| `PROXYU_HOST` | `your-proxyu-host:443`, to replace | ProxyU server address |
| `DASHBOARDU_URL` | `https://dashboardu.datau.jibe.cloud` | DashboardU the links open |
| `PROXYU_PRIVATE_KEY` | `/app/resources/tls/prod/proxyu0.key` | Private key path |
| `PROXYU_CERTIFICATE` | `/app/resources/tls/prod/proxyu0.crt` | Certificate path |
| `PROXYU_ROOT_CERT` | `/app/resources/tls/prod/root.crt` | Root CA cert path |
| `DB_FILENAME` | `/app/data/proxyu-demo.db` | Database file path |
| `SERVER_PORT` | `8080` | Spring Boot port |

## Docker commands

```bash
docker-compose up               # start services
docker-compose up -d            # start in the background
docker-compose logs -f dp-demo-app   # view logs
docker-compose down             # stop services
docker-compose up --build       # rebuild and restart
```

## Important notes

!!! warning "ProxyU server required"
    This application **cannot run standalone**. It requires:

    1. A **ProxyU server** running and accessible — update `PROXYU_HOST` to point at an existing
       ProxyU server.
    2. **Valid certificates** issued by the DataU CA, placed in `src/main/resources/tls/prod/`.

    The app will start but fail to connect to ProxyU if the server isn't running (you'll see
    `io.grpc.StatusRuntimeException: UNAVAILABLE`). This is expected until you have a running ProxyU
    server.

## Next steps

1. Contact **[datau.support@jibecompany.com](mailto:datau.support@jibecompany.com)** to obtain your
   ProxyU server endpoint details and TLS certificates.
2. Test the flow: start the services, call `/correlation`, click the correlation link, then request
   a permission.

See [Troubleshooting](troubleshooting.md) if you hit errors.
