# ProxyU Java Client

!!! info "SDK 4.0.0 — latest"
    You are reading the documentation for **ProxyU Java Client 4.0.0**, the current release.

    Upgrading from [3.0.0](#upgrading-from-300) or [2.0.0](#upgrading-from-200)? Still on an older SDK? See
    [previous versions](#previous-versions).

The **ProxyU Java Client (SDK)** lets your JVM application integrate with the DataU platform:
correlate with data subjects, request permission for specific data, and receive that data through
callbacks — all over a secure gRPC + mTLS channel to a ProxyU instance.

!!! question "Requirements"
    - **Java 17**
    - To integrate you'll need a ProxyU server endpoint and TLS certificates issued by the DataU CA.
    Contact **[datau.support@jibecompany.com](mailto:datau.support@jibecompany.com)** to get set up.

## Downloads

The current release is **4.0.0**.

| Package | File | |
| --- | --- | --- |
| **Java Client SDK** | `proxyu-java-client-SDK-4.0.0.zip` | [:octicons-download-24: Download](https://drive.google.com/file/d/1P_nRHDP2oFB7bhN8JQfBZac-81whlV-l/view?usp=sharing) |
| **Demo application** | `proxyu-java-client-demo-app-4.0.0.zip` | [:octicons-download-24: Download](https://drive.google.com/file/d/1wg9rcMHnst1Sm0Z3y0DEOGdBTFHK5TBH/view?usp=sharing) |

## Integrate the SDK as a library

Integrate the SDK directly into your own application.

1. Copy the contents of [`proxyu-java-client-SDK-4.0.0.zip`](#downloads) to
   `~/.m2/repository/com/jibecompany/proxyu-java-client/4.0.0/`.

2. Add the Maven dependency:

    ```xml
    <!-- ProxyU Java SDK -->
    <dependency>
        <groupId>com.jibecompany</groupId>
        <artifactId>proxyu-java-client</artifactId>
        <version>${version}</version>
    </dependency>
    ```

3. Set these properties in your `application.properties`:

    ```properties
    proxyU.host=proxyu:9365                      # proxyU FQDN and port/server endpoint you got from the support team
    proxyU.privateKey=path/to/proxyu.key         # private key for the mTLS connection
    proxyU.certificate=path/to/proxyu.pem        # public key for the mTLS connection
    proxyU.rootCertificate=path/to/root.crt      # root certificate for trust
    ```

4. Implement the **`ProxyUClientStorage`** interface — provide your own custom DB implementation.
5. Implement the **`ProxyUClientCallbacks`** interface — provide behaviour for handling the received data.
6. Import **`ProxyUClientConfiguration`** in your configuration file and define the
   `proxyUClientStorage`, `proxyUClientCallbacks`, and `proxyUClient` beans:

    ```java
    @Bean
    ProxyUClientStorage proxyUClientStorage() {
        return new StorageService();
    }

    @Bean
    ProxyUClientCallbacks proxyUClientCallbacks() {
        return new ClientCallbacks();
    }

    @Bean
    ProxyUClient proxyUClient(
            ManagedChannel channel,
            ProxyUClientStorage proxyUClientStorage,
            ProxyUClientCallbacks proxyUClientCallbacks
    ) {
        return new ProxyUClient(channel, proxyUClientStorage, proxyUClientCallbacks);
    }
    ```

7. Inject `proxyUClient` in your service:

    ```java
    private final ProxyUClient proxyUClient;

    public DemoService(ProxyUClient proxyUClient) {
        this.proxyUClient = proxyUClient;
    }
    ```

Then use the client to drive the flows — see [SDK capabilities](#sdk-capabilities). The
[Demo Application](../demo-app.md) shows all of these integration steps in a working example.

## Public API

| Type | Purpose |
| --- | --- |
| `ProxyUClient` | Entry point — correlation, document submission, permission requests, graph traversal |
| `ProxyUClientConfiguration` | Spring configuration; builds the mTLS `ManagedChannel` |
| `ProxyUClientStorage` | **You implement this** — persistence for client state |
| `ProxyUClientCallbacks` | **You implement this** — inbound public keys, granted status, data |
| `ProxyUClientUtils` | Static helpers — UUID/`ByteString` conversion, MIME-type constants, reading files as `UserData` |
| `EncodedCorrelationMessage`, `EncodedPermissionMessage`, `EncodedPermissionMessageBatch` | What you send to the data subject, as a DashboardU link or a QR code |
| `DecodeLinkBuilder` | Builds the DashboardU link, with an optional redirect back to your app |
| `QRCodeBuilder` | Builds the QR code of a permission request, as a PNG image |
| `CorrelationMessage`, `PermissionMessage` | The decoded messages your callbacks receive |
| `LegalPolicyDocument` | Terms & Conditions URL + SHA3-256 hash |
| `DataIdentificationGraphNode` | Data Identification Graph model |
| `UserData` | Data received from a data subject |

### `ProxyUClient` methods

| Method | Purpose |
| --- | --- |
| `createCorrelationMessage()` | Start the correlation flow; returns the message to send as a QR code or DashboardU link |
| `submitDocument(LegalPolicyDocument)` | Register your Terms & Conditions (public URL + SHA3-256 hash) |
| `createPermissionRequestMessage(...)` | Request consent for a specific data type |
| `createPermissionBatchRequest(List<PermissionRequest>)` | Request several permissions from one data subject behind a single link |
| `createLegalPolicyDocumentHtml(...)` | Generate the HTML legal policy document for a permission, ready to publish and hash |
| `getDataIdentificationGraphRootNodes()` | Fetch the root nodes of the Data Identification Graph |
| `getDataIdentificationGraphDotRepresentation()` | The whole graph as Graphviz DOT source, for inspecting it by eye |
| `traverseAndGetAllDataNodes(...)` / `traverseAndGetAllNodesByType(...)` | Flatten the graph so you can filter nodes by key or MIME type |

## SDK capabilities

!!! warning "Respect parameter sizes"
    Make sure you respect the size limits of each parameter when calling the methods below. You can
    find the size of each parameter in the method's description in the Java documentation.

### Correlation

Correlation links your application to a data subject's DataU identity.

```mermaid
sequenceDiagram
    autonumber
    participant FE as Processor Frontend
    participant BE as Processor Backend
    participant PX as Processor ProxyU server
    participant DU as DashboardU

    FE->>BE: request for getting correlation message url
    BE->>PX: request for creating correlation message
    Note over PX: generate correlation message
    PX-->>BE: return correlation message
    BE-->>FE: correlation message url response
    FE->>DU: user clicks button or QR<br/>with correlation message url
    Note over DU: consume correlation message
    DU-->>BE: subject public key response
```

### Generating a correlation message

Use `proxyUClient#createCorrelationMessage` to create a correlation message.

To use the correlation message you have two options:

- **Option A** — A **QR code** that your Data Subject scans with the DashboardU app. `toQRCode()`
  returns it as a PNG image:

    ```java
    byte[] png = proxyUClient.createCorrelationMessage().toQRCode();
    ```

- **Option B** — A **button** that takes the Data Subject to DashboardU. `toDecodeLink(...)` builds
  the link:

    ```java
    String link = proxyUClient.createCorrelationMessage()
            .toDecodeLink("https://dashboardu.datau.jibe.cloud")
            .build();
    ```

| Environment | DashboardU base URL |
| --- | --- |
| **STAGE** | `https://dashboardu.datau-stage.jibe.cloud` |
| **PROD** | `https://dashboardu.datau.jibe.cloud` |

!!! example "Example"
    On **PROD**, the link looks like this. The SDK takes care of the URL encoding:

    ```text
    https://dashboardu.datau.jibe.cloud/#/decode?message=1kC0HYOItVV8gUNrdwCjYh1zw47IvQRdAIqZ3ukao0cDESPhhi_r8X5ZthJtFMZFXhYr6BC4qFht0x5evjAnBYT4g_NU1kcLqeOe4tHZXbBy6Yu21qO5EDojVlUQPUnWizw8d9nm3SXrcxb9N9ytdg%3D%3D
    ```

If you need the message itself, `getB64Message()` returns it as url-safe base64, and
`CorrelationMessage.fromBase64(...)` decodes it, for example to read its `getCorrelationId()`.

Upon consuming the link, the correlation message is decoded and the correlation between the Data
Processor (you) and the Data Subject will take place and you will receive the result (the id of the user - their public key).

### Handling the result

- Implement the **`onPublicKeyReceived`** callback. Use it to save the `publicKey:correlationMessage`
  mapping for later use when generating permission-request messages, and to link the `publicKey` with
  a user via the `correlationMessage` received both here and in `proxyUClient#createCorrelationMessage`.
- A correlation message is valid **72 hours** from the moment it was generated.

### Redirecting the user back to your app

To send the user back to your application once the correlation is done in DashboardU, add a redirect
to the link:

```java
String link = proxyUClient.createCorrelationMessage()
        .toDecodeLink("https://dashboardu.datau.jibe.cloud")
        .withRedirectUri("https://your.application.com/welcome")
        .build();
```

- Pass the redirect URI **as it is, not URL-encoded** — the SDK encodes it.
- By default, the user is redirected in the same tab. Add `.withTargetBlank()` to open your
  application in a new tab.
- Redirects apply to links only; they are not part of the QR code.

### Document submission

Submit a document with your **Terms & Conditions** for the permission request. The Data Subject will be able to consult this document when giving consent.

Use `proxyUClient#submitDocument` with a `LegalPolicyDocument` object containing:

- The **URL** where the document is stored. This must be a public URL (like a CDN or served by your app).
- The **SHA3-256 hash** of the document in Hex format.

!!! example
    For the document at
    `https://repo.maven.apache.org/maven2/springframework/spring-web/1.2.6/maven-metadata.xml`, the
    SHA3-256 hash in Hex would be
    `4025edc8feca5c9e7a387b78a4ff4b9860d7723039e4e269d177c384cfdc745d`.

It returns `SUCCESS` once the document is accepted. When the document is refused, for example because
the hash does not match the document at the URL, it throws an `IllegalArgumentException` with the reason.

#### Generating the document

Instead of writing the document yourself, you can let the SDK generate it.
`ProxyUClient.createLegalPolicyDocumentHtml(...)` returns an HTML page for one permission. It states what
is shared, for which process, for what purpose, and the reward.

```java
String process = "b4f3e53e-7af4-46b0-8bab-5256ff420080"; // the UUID of your activity

String html = ProxyUClient.createLegalPolicyDocumentHtml(
        "Phone number",                                   // description of the requested data
        process,
        Map.of(process, "Contacting study participants"), // process UUID -> description
        Reason.SCIENTIFIC_RESEARCH.uuid().toString(),
        30,                                               // reward points
        "Your own terms, as plain text."                  // optional, may be null
);

byte[] hash = MessageDigest.getInstance("SHA3-256").digest(html.getBytes(StandardCharsets.UTF_8));
```

1. Publish the page at a public URL, byte for byte as it was generated.
2. Submit its URL and hash with `submitDocument`.
3. Use the same hash as the `policy` of the permission request, along with the same `process` and
   `reason`.

- The reason must be one of `ProxyUClientUtils.Reason`, and `processes` must describe the `process` you
  pass. Otherwise the method throws an `IllegalArgumentException`.
- Your own terms are shown as plain text, not as HTML. Separate paragraphs with a blank line.
- Changing the page changes its hash, so permissions that refer to the old version no longer match it.

### Permission

Permission requests the subject's consent to access specific data.

```mermaid
sequenceDiagram
    autonumber
    participant FE as Processor Frontend
    participant BE as Processor Backend
    participant PX as Processor ProxyU server
    participant DU as DashboardU

    FE->>BE: request for getting permission message url
    BE->>PX: use subject public key in request<br/>for creating permission message
    Note over PX: generate permission message
    PX-->>BE: return permission message
    BE-->>FE: permission message url response
    FE->>DU: user clicks button or QR<br/>with permission message url
    Note over DU: consume permission message
    Note over DU: display permission request details
    Note over DU: subject fills in the requested data<br/>and gives consent
    DU->>PX: data supply request
    PX->>BE: data supply request
```

### Generating a permission message

Use `proxyUClient#createPermissionRequestMessage` to create a permission message. Its parameters:

| Parameter | How to build it |
| --- | --- |
| **subject** | The ID of the Data Subject - public key received in `ClientCallbacks#onPublicKeyReceived` after the `correlation` flow is completed. |
| **data** | The ID of the data type to request from the Data Subject - One of the UUIDs present in the Data Identification Graph. [See below](#getting-the-data-id). |
| **process** | The UUID of the activity you need the data for. If you [generate the legal policy document](#generating-the-document), use the same UUID there. |
| **reason** | The purpose of the request, one of the standardised reasons in `ProxyUClientUtils.Reason`: `UUIDToByteString(Reason.SCIENTIFIC_RESEARCH.uuid())`. |
| **policy** | The SHA3-256 file hash (Hex) of the Terms & Conditions document. |
| **from** | Unix UTC timestamp **in seconds** from which the permission is valid. |
| **until** | Unix UTC timestamp **in seconds** until which the permission is valid. |
| **amount** | Not yet implemented — send `0`. |
| **level** | Not yet implemented — send `0`. |
| **rewardPoints** | Number of points awarded to the Data Subject on granting consent. Set to `0` to skip rewards. |

The parameters are positional and listed above in call order.

!!! warning "`from` and `until` are in seconds, not milliseconds"
    They are decoded with `Instant.ofEpochSecond`, so use
    `Instant.now().getEpochSecond()` — passing `System.currentTimeMillis()` yields a
    timestamp tens of thousands of years in the future and the permission will not
    behave as you expect.

    ```java
    long from  = Instant.now().getEpochSecond();
    long until = Instant.now().plus(30, ChronoUnit.DAYS).getEpochSecond();
    ```

#### Getting the Data ID

Every data field you can request is registered in the **Data Identification Graph**, stored on the
blockchain. Each node in the graph has a UUID, and that UUID is the `data` parameter above.

The graph holds two categories of data type:

| Category | MIME type                   |
| --- |-----------------------------|
| Simple | `text/plain; charset=UTF-8` |
| Simple | `text/csv; charset=UTF-8`   |
| Simple | `image/*`                   |
| Composite | `application/datau+node`    |

How you get the ID depends on whether it is fixed or varies per request:

=== "A — one fixed data ID"

    If every permission request asks for the same data, inspect the graph once and use the UUID
    directly.

    Call `proxyUClient#getDataIdentificationGraphDotRepresentation` to get the graph as
    [DOT](https://graphviz.org/doc/info/lang.html) source, then render it in any Graphviz viewer —
    for example [GraphvizOnline](https://dreampuf.github.io/GraphvizOnline) or
    [Edotor](https://edotor.net).

    Pick the ID you need and pass it to the permission message:

    ```java
    ByteString data = ProxyUClientUtils.UUIDStringToByteString("0ee84dd4-90fe-4491-9943-733137753bed");
    // ...
    demoService.createPermissionRequestMessage(subject, data, ...);
    ```

=== "B — data ID chosen at runtime"

    If the data ID varies, read the graph through the API instead.

    1.  Fetch the root nodes, then flatten them so you can filter:

        ```java
        List<Proxyu.DataIDGraphNode> roots = proxyUClient.getDataIdentificationGraphRootNodes();

        // every data node in the graph
        Map<String, Proxyu.DataIDGraphNode> all =
                proxyUClient.traverseAndGetAllDataNodes(roots);

        // only the nodes of one MIME type
        Map<String, Proxyu.DataIDGraphNode> simple =
                proxyUClient.traverseAndGetAllNodesByType(roots, "text/plain; charset=UTF-8");
        ```

    2.  Filter on `Proxyu.DataIDGraphNode#getKey` or `Proxyu.DataIDGraphNode#getMime` to find the
        node you want.

    3.  Convert that node's UUID with `ProxyUClientUtils#UUIDStringToByteString` and pass it as
        `data`.

### Using the permission message

As with correlation, send it as a QR code (**Option A**) or a DashboardU link (**Option B**):

```java
EncodedPermissionMessage message = proxyUClient.createPermissionRequestMessage(...);

byte[] png = message.toQRCode().build();
String link = message.toDecodeLink("https://dashboardu.datau.jibe.cloud").build();
```

Add `.withConsentOnly()` before `.build()`, on the link, the QR code or both, to ask the Data Subject for
their consent only, without asking them to fill in the data.

Upon consuming the link, the permission message is decoded into a permission request for the data you
created it for.

### Handling the result

- Implement the **`onGrantedStatusReceived`** callback. Use it to save the `granted:permissionMessage`
  mapping, so you can later link the granted status with a user via the `permissionMessage` received
  both here and in `proxyUClient#createPermissionRequestMessage`.
- A permission message is valid **72 hours** from the moment it was generated.

### Redirecting the user back to your app

Permission links take the same options as [correlation links](#redirecting-the-user-back-to-your-app).
The user is sent back after they approve or deny the permission:

```java
String link = message.toDecodeLink("https://dashboardu.datau.jibe.cloud")
        .withRedirectUri("https://your.application.com/permissions")
        .withTargetBlank()   // optional: open your app in a new tab
        .withConsentOnly()   // optional: ask for consent only
        .build();
```

### Requesting several permissions at once

Use `proxyUClient#createPermissionBatchRequest` to put up to **100** permission requests for one Data
Subject behind a single link or QR code. The Data Subject answers all of them together, and each one
is still its own permission.

```java
List<Proxyu.PermissionRequest> requests = dataIds.stream()
        .map(dataId -> Proxyu.PermissionRequest.newBuilder()
                .setPublicKey(subject)
                .setData(ProxyUClientUtils.UUIDStringToByteString(dataId))
                .setProcess(process)
                .setReason(reason)
                .setPolicy(policy)
                .setFrom(from)
                .setUntil(until)
                .setRewardPoints(rewardPoints)
                .build())
        .toList();

EncodedPermissionMessageBatch batch = proxyUClient.createPermissionBatchRequest(requests);
String link = batch.toDecodeLink("https://dashboardu.datau.jibe.cloud").build();
```

- All requests must be for the same Data Subject, and the same data can't be requested twice under the
  same process. ProxyU refuses such a batch, and the SDK throws an `IllegalArgumentException` with the
  reason.
- **`onGrantedStatusReceived`** is called for every request in the batch.
- **`onPermissionBatchCompleted`** is called with the batch ID when the batch is finished: every
  request was answered, or the batch timed out. Match it with `batch.getBatchId()`. Implementing it is
  optional.
- The link takes the same options as a single permission link.

### Handling errors

`createCorrelationMessage`, `createPermissionRequestMessage`, `createPermissionBatchRequest` and
`submitDocument` throw when they fail:

| Exception | When |
| --- | --- |
| `IllegalArgumentException` | The request was refused. The message says why. |
| `StatusRuntimeException` | The call failed for another reason, for example `UNAVAILABLE` when the ProxyU server can't be reached. |

The three `create...` methods wait up to **10 seconds** for ProxyU, then fail with the status
`DEADLINE_EXCEEDED`. The request is cancelled, so no callback arrives for it later.

## Using the Reward Mechanism

Reward points let you credit a Data Subject for granting a permission, and let them spend those
points in a rewards catalog you host.

1.  Set `rewardPoints` to the number of points to award when you create the permission message.
    Set it to `0` to skip rewards for that request.

2.  When the Data Subject grants the permission, the SDK calls
    `onGrantedStatusReceived(boolean granted, PermissionMessage permissionMessage)`. Read the points
    off the message and credit the user. This example awards points only the first time a user grants
    permission for a data type (strategy 1 in step 4):

    ```java
    public void onGrantedStatusReceived(boolean permissionGranted, PermissionMessage permissionMessage) {
        // persist the granted status for data X for user Y
        // ...

        // reward logic
        if (permissionGranted) {
            awardRewardPoints(permissionMessage);
        }
    }

    private void awardRewardPoints(PermissionMessage permissionMessage) {
        int rewardPoints = permissionMessage.getRewardPoints();
        if (rewardPoints <= 0) {
            return;
        }

        String subjectId = permissionMessage.getB64SubjectPublicKey();
        String dataId = permissionMessage.getDataId();

        // already rewarded for this data type: the user revoked the permission and granted it again
        if (awardedRewardRepository.existsBySubjectIdAndDataId(subjectId, dataId)) {
            return;
        }

        userRepository.findOneByDataUSubjectId(subjectId).ifPresentOrElse(
            user -> {
                int currentPoints = user.getDatauPoints() != null ? user.getDatauPoints() : 0;
                user.setDatauPoints(currentPoints + rewardPoints);
                userRepository.save(user);
                awardedRewardRepository.save(new AwardedReward(subjectId, dataId, rewardPoints));
            },
            () -> logger.log(
                Level.INFO, "Could not find user to award reward points for DataU subject: " + subjectId
            )
        );
    }
    ```

    `AwardedReward` is a table in your own database that records which data types each user was rewarded
    for. Keep its rows when a permission is revoked, and save both changes in one transaction.

3.  Implement a rewards catalog page at `https://your.application.com/rewards-catalog`, where the
    Data Subject can spend their points. DataU (DashboardU) will display that URL, so Data Subjects can explore
    the rewards you offer for their accumulated points.

    !!! note "Data Processor Rewards Catalog Example"
        ![Rewards catalog](../../assets/rewards-catalog.png)

    If you want to offer different points for different data, add a rewards configurator to your
    app that stores a points-per-data-type configuration in your database. When you create a
    permission request for that data type, look up the configured points and set `rewardPoints`
    accordingly.

    !!! note "Data Processor Rewards Configurator Example"
        ![Rewards configurator](../../assets/rewards-configurator.png)

4.  When a Data Subject redeems a reward, subtract the consumed amount from their available points
    in your database.

    Also decide what happens to the points when a Data Subject revokes a permission, or grants it again
    later. There are three strategies, depending on the user experience you want:

    **Strategy 1: First-time only.** Points are awarded once per data type, and kept after a revocation.
    When a user grants permission for a data type, for example "Weight", check whether they granted it
    before:

    - If they did, they already got the points for it. Don't award them again.
    - If they didn't, this is their first time. Award the points.

    **Strategy 2: Clawback.** A fair trade: users keep the points only while you have access to their
    data.

    - **Permission granted:** add the points to the balance, for example +50, and set the permission's
      status to active.
    - **Permission revoked:** subtract the same points, -50, and set the status to revoked.

    If a user earns 50 points, spends them all in your rewards catalog, and then revokes the permission,
    their balance drops to -50.

    **Strategy 3: Streaming points.** Instead of, say, 100 points upfront, award 1 point per day (or per
    week) for as long as the permission stays active.

    !!! info "How you find out about a revocation"
        A revocation does not call `onGrantedStatusReceived`. The SDK calls
        `ProxyUClientStorage#deleteData(subjectPublicKey, dataUUID, processUUID)` instead. It doesn't
        include the reward points, so for strategy 2, save the points you awarded together with the
        permission when it is granted.

## Upgrading from 3.0.0

| 3.0.0 | 4.0.0 |
| --- | --- |
| `createCorrelationMessage()` returns a `String` | Returns an `EncodedCorrelationMessage`; `getB64Message()` gives the string |
| `createPermissionRequestMessage(...)` returns a `String` | Returns an `EncodedPermissionMessage`; `getB64Message()` gives the string |
| `PermissionBatch` | Renamed to `EncodedPermissionMessageBatch` |
| `PermissionBatch#toDecodeLink(...)` returns a `String` | Returns a `DecodeLinkBuilder`; end with `.build()` |
| `PermissionBatch#toDecodeQuery()` | Removed; use `toDecodeLink(...)` for a link or `toQRCode().build()` for a QR code |
| You append `&redirect_uri=`, `&target=_blank` or `&consent_only` to the link | `withRedirectUri(...)`, `withTargetBlank()` and `withConsentOnly()` |
| `DataIdentificationGraph` | Removed; use `getDataIdentificationGraphRootNodes()` |

## Upgrading from 2.0.0

1. Apply the [changes made in 3.0.0](v3.0.0.md#changes-since-200): errors are now thrown, and messages are
   url-safe base64.
2. Then apply the [changes from 3.0.0](#upgrading-from-300) above. You can skip the ones about
   `PermissionBatch`, which 2.0.0 doesn't have.

!!! warning "Needs a ProxyU server with permission batches"
    Since 3.0.0, the SDK can request several permissions at once with `createPermissionBatchRequest`, which
    older ProxyU servers do not support. Check with
    [datau.support@jibecompany.com](mailto:datau.support@jibecompany.com) before you upgrade from
    2.0.0 or earlier. If you already use 3.0.0, nothing changes here.

## Previous versions

Documentation for superseded SDK releases is kept online so existing integrations stay supported.
These pages are frozen at the release they document and are not updated.

| SDK version | Status | Documentation |
| --- | --- | --- |
| **4.0.0** | Current | This page |
| 3.0.0 | Archived | [ProxyU Java Client 3.0.0](v3.0.0.md) |
| 2.0.0 | Archived | [ProxyU Java Client 2.0.0](v2.0.0.md) |
| 1.1.0 | Archived | [ProxyU Java Client 1.1.0](v1.1.0.md) |
