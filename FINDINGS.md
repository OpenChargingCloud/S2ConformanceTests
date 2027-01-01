# Findings

What the tests of WWCP S2 against s2-python, s2-rust and s2auth, against the S2 CEM library
of the ElaadNL Residential Flexibility initiative, against the S2 documentation and — on
Linux — against its own foundation Hermod found, with the test that reproduces each
finding, the place upstream and the consequence for WWCP S2. Every finding of the "Known
issues" kind is marked in its test with `Interop.KnownIssue(...)`: the test ends with a warning
(the test adapter shows it as skipped) while the issue exists and fails once the upstream
behaviour changes, so that the marker gets removed and the fix recorded here.

State on 2027-01-01: WWCP S2 `6c46d07` (.NET 11), Hermod `7c5a71f`, Styx `677bee7`, s2-python
v0.12.0 (`9848e38`), s2-rust `afedaa4` (2026-09, after 0.3.0), s2auth `29424c8` (after v0.1.2),
resflex-open-s2-hems-connector `0c9fc41` (v1.0.0 plus a new SECURITY.md), s2-json `02772ed`
(v1.0.0 plus the ControlType description erratum of s2-json#32), s2-connect v1.0
(`d434762`), s2-documentation `c5d17e4`. 135 tests: 110 passed, 25 known issues, 0 failed —
on Windows 11 with the S2 Connect drivers of s2-rust inside WSL. Every s2-python finding
below was found in 0.10.0 and is still present in 0.12.0. Linux (Debian 13, everything
native) has passed since Hermod `3d92759` (H1, H2 below) and is gated by ci.yml.

## The specification texts the tests hold the implementations to

* S2 JSON v1.0.0: the schemas embedded in WWCP S2 (`libs/WWCP_S2/WWCP_S2/Schemas/S2JSON/v1.0.0`)
  and the semantic rules of their descriptions (PLAN.md §3.3 of WWCP S2).
* S2 Connect 1.0.0, "Challenge response process"
  (`website/s2c_versioned_docs/version-1.0.0/discovery-pairing-authentication.md` in
  [flexiblepower/s2-documentation](https://github.com/flexiblepower/s2-documentation)):

  > When the pairing server is deployed in the LAN: `R = HMAC(C, T || F)`
  > When the pairing server is deployed in the WAN: `R = HMAC(C, T || D)`

  > SHA256 certificate fingerprints are encoded into a hexadecimal string, and must be decoded as
  > hexadecimal string before it can be used as input […]. The pairing token and domain name are
  > strings, which need to be converted into binary data using the ASCII table.

  with `T` the pairing token, `F` the SHA-256 fingerprint of the TLS server (leaf) certificate and
  `D` the domain name of the HTTPS server. Pairing tokens match `^[0-9a-zA-Z]{4,}$` (dynamic) and
  `^[0-9a-zA-Z]{6,}$` (static).
* S2 Connect 1.0.0, session initiation (the same document, and the OpenAPI files pinned in
  `libs/s2-connect/openapi`): the connection details of the pairing carry

  > `initiateSessionUrl` | The base URL for the connection process (does not include the version number)

  and session initiation is `POST /[version]/initiateSession` followed by
  `POST /[version]/confirmAccessToken`, both with the access token as bearer authorization
  (`securitySchemes.accessToken: http, bearer`); `confirmAccessToken` is answered with 200 and
  the `WebSocketCommunicationDetails` (`communicationProtocol`, `websocketToken`,
  `websocketUrl`), `unpair` with 204.
* RFC 7230 §3: an HTTP request line ends with CRLF (a recipient MAY accept a bare LF; a
  sender must not rely on it).

WWCP S2 follows both; the deviations below are on the side of the reference implementations,
except where marked as a consequence for WWCP S2.

## s2-python 0.10.0 to 0.12.0

### Known issues

| # | Finding | Test | Where in s2-python |
|---|---|---|---|
| P1 | `PPBCPowerSequenceContainerStatus.progress` is declared as `uuid.UUID` although the schema defines a `Duration` (milliseconds); every `PPBC.PowerProfileStatus` that carries a progress is rejected with "UUID input should be a string, bytes or UUID object". | `PythonMessageRoundTripTests.EveryMessage_SurvivesARoundTripThroughS2Python(PPBC.PowerProfileStatus)` | `src/s2python/ppbc/ppbc_power_sequence_container_status.py` |
| P2 | The DDBC models deviate from s2-json v1.0.0: `DDBCOperationMode` requires a field `id` next to the generated `Id` (the source comments "? Id vs id") and a *list* for `supply_range` instead of one `NumberRange`; `DDBCSystemDescription` requires a `present_demand_rate` field that v1.0.0 does not define. A v1.0.0 `DDBC.SystemDescription` is therefore rejected with three validation errors. | `…(DDBC.SystemDescription)` | `src/s2python/ddbc/ddbc_operation_mode.py`, `src/s2python/generated/gen_s2.py` (`DDBCSystemDescription`) |
| P3 | The message `DDBC.PresentDemandStatus` does not exist ("Unable to parse DDBC.PresentDemandStatus as an S2 message. Type unknown."), so an RM cannot report its present demand to an s2-python CEM. | `…(DDBC.PresentDemandStatus)` | `src/s2python/s2_parser.py` (`TYPE_TO_MESSAGE_CLASS`) |
| P4 | The range of `operation_mode_factor` (0 to 1, schema description) is not enforced; an `FRBC.Instruction` with factor 1.5 is accepted. WWCP S2 rejects it. | `PythonMessageRoundTripTests.OperationModeFactorAboveOne_IsRejectedByWWCP_ButAcceptedByS2Python_KnownIssue` | `src/s2python/generated/gen_s2.py` (no `ge`/`le` constraint) |

P2 and P3 look like the models were generated from an older draft in which the demand rate was
part of the system description; s2-rust shows the same shape (R6).

### Behaviour WWCP S2 has to account for (no defect, no test marker)

* A message without a registered handler gets **no** `ReceptionStatus` (logged as "Received an
  event of type … but no handler is registered. Ignoring the event."), and a sender waiting for a
  `ReceptionStatus` gives up after 5 s and stops the whole connection
  (`S2AsyncConnection.send_msg_and_await_reception_status`). WWCP S2 therefore does not close a
  session on a missing `ReceptionStatus` by default (`S2SessionOptions.CloseOnReceptionTimeout`)
  and answers every message within the pipeline. The drivers register handlers for
  `SessionRequest` and `RevokeObject`, which s2-python's `ResourceManagerHandler` does not.
* When the peer closes the socket right after a message, s2-python can lose that message: the
  receive loop ends, `run()` cancels the handler task before it processed the queued message. The
  test of the no-common-version case (`PythonRMAgainstWWCPCEMTests.NoCommonVersion_TheCEMTerminatesTheSession`)
  takes its evidence from either side because of this.
* The identifiers are `uuid.UUID` fields and timestamps are `AwareDatetime`, so non-UUID ids and
  naive timestamps are rejected although the ID schema only requires `[a-zA-Z0-9\-_:]{2,64}`.
  WWCP S2 offers the same strictness through `S2ParserOptions.Strict` (`RequireUUIDs`,
  `RejectNaiveTimestamps`); the tests confirm that both reject the same inputs.
* The announced protocol version is `0.0.2-beta` (`s2python/version.py`); WWCP S2 treats it as a
  legacy alias of the v1.0.0 message set and selects it (PLAN.md D10).
* Since 0.12.0 a `ReceptionStatus` that nobody awaits — unsolicited, late or a duplicate — is
  dropped silently (`ReceptionStatusAwaiter.expect`); before, a duplicate ended the connection.
  s2-python therefore no longer notices a peer that answers twice. The driver counts the statuses
  per message itself, so that "exactly one `ReceptionStatus`" stays tested from its side.
* It supports Python 3.11 to 3.15 (`requires-python = ">=3.11, < 3.16"`); the harness creates its
  venv from the newest 3.11–3.14 interpreter it finds.

### Confirmed to work

* 33 of the 36 messages survive a parse/re-serialise round trip through s2-python and are equal
  to the original after WWCP S2's strict parse (all but P1–P3).
* Both implementations reject non-UUID identifiers and naive timestamps (WWCP S2 in strict mode),
  unknown message types, missing and additional properties, unknown enumeration values and
  inverted ranges.
* Plain S2-JSON-over-WebSocket sessions in both directions
  (`PythonRMAgainstWWCPCEMTests`, `PythonCEMAgainstWWCPRMTests`): the `Handshake` exchange with
  the selection of `0.0.2-beta`, of `v1.0.0` when the s2-python CEM accepts it, and the
  `SessionRequest TERMINATE` without a common version; `ResourceManagerDetails`,
  `SelectControlType`, the FRBC system description, storage and actuator status, an
  `FRBC.Instruction` with its `InstructionStatusUpdate`, `SessionRequest TERMINATE`; exactly one
  `ReceptionStatus` per message; every message on the wire schema valid.
* The `ReceptionStatus` rules of WWCP S2 seen from s2-python: `INVALID_DATA` with the null
  message id for non-JSON, `INVALID_MESSAGE` for an unknown message type, `INVALID_CONTENT` for a
  control-type message before a control type was selected (the session survives), and 401 for a
  wrong bearer token.

## s2-rust (main, 2026-09)

### Known issues

| # | Finding | Test | Where in s2-rust |
|---|---|---|---|
| R1 | The pairing token text is decoded as standard Base64 before it enters the HMAC (`PairingToken::from_str`, `Display` re-encodes), instead of being used as the ASCII bytes of the text the specification prescribes. The responses of both sides differ for every token; the WWCP S2 pairing client ends the attempt in step 4 with `ChallengeResponseMismatch`. | `RustChallengeResponseTests.LAN_S2RustDecodesTheTokenAsBase64_KnownIssue`, `RustPairingTests.WWCPPairingClient_AgainstS2RustBase64TokenDecoding_KnownIssue` | `s2energy-connection/src/pairing/server.rs` (`impl FromStr for PairingToken`), `pairing/mod.rs` (`HmacChallenge::sha256`) |
| R2 | As a consequence of R1, a token whose length is not a multiple of four (e.g. a six character dynamic token, valid per `^[0-9a-zA-Z]{4,}$`) cannot be parsed at all (Base64 padding). | `RustChallengeResponseTests.DynamicTokenOfSixCharacters_IsNotParsableByS2Rust_KnownIssue` | same |
| R3 | WAN pairing servers compute `R = HMAC(C, T)`; the domain name `D` of the formula `R = HMAC(C, T \|\| D)` is left out. | `RustChallengeResponseTests.WAN_S2RustOmitsTheDomainName_KnownIssue`, `RustPairingTests.WWCPPairingClient_AgainstS2RustWANFormula_KnownIssue` | `pairing/mod.rs` (`Network::Wan => mac.update(pairing_token)`) |
| R4 | The pairing client selects the challenge-response formula solely from the host of the pairing URL: a host ending with `.local` gets the LAN formula, anything else, IP addresses included, the WAN formula. The deployment the server announces in `serverEndpointDescription.deployment` is not used. A LAN server addressed by IP therefore fails with `InvalidToken`. | no dedicated test; the reverse-direction tests address the WWCP S2 endpoint as `wwcp-cem.local` because of it | `pairing/client.rs` (`base_url.domain() … ends_with(".local")`) |
| R5 | For `.local` pairing URLs the client verifies TLS with its own verifier that takes the *last certificate the server transmits* as the trust anchor (trust on first use) and has no anchor at all when the server sends only its leaf: the TLS handshake then fails. Hermod's TLS server sends only the leaf (the D13 spike of WWCP S2), so the LAN pairing s2-rust → WWCP S2 cannot complete today. **Consequence for WWCP S2**: to serve s2-rust LAN pairing clients, Hermod would have to transmit the self-signed certificate as its own chain element (or a real root). | `RustPairingTests.S2RustPairingClient_PairsWithTheWWCPPairingServer_LAN_KnownIssue`, `RustPairingTests.S2RustPairingClient_AgainstTheWWCPSelfSignedLANCertificate_KnownIssue` | `pairing/transport.rs` (`HashingCertificateVerifier`: `intermediates.last().unwrap_or(&fallback)`); the same pattern in `communication/transport.rs` (`HashedCertificateVerifier`) when a `certificate_hash` is pinned |
| R6 | The `Message` enum of `s2energy-messaging` has no `DDBC.PresentDemandStatus` variant, and its `DDBC.SystemDescription` requires a `present_demand_rate` field that v1.0.0 does not define (the same older shape as s2-python's P2/P3). | `RustMessageRoundTripTests.EveryMessage_SurvivesARoundTripThroughS2Rust(DDBC.SystemDescription)`, `…(DDBC.PresentDemandStatus)` | `s2energy-messaging/src/s2.schema.json` |
| R7 | Semantic rules of the schema descriptions are not enforced: `start_of_range ≤ end_of_range` (an inverted `fill_level_range` is accepted) and `operation_mode_factor` in 0..1 (typify generates no numeric bounds). WWCP S2 rejects both. | `RustMessageRoundTripTests.InvertedRange_IsRejectedByWWCP_ButAcceptedByS2Rust_KnownIssue`, `…OperationModeFactorAboveOne_IsRejectedByWWCP_ButAcceptedByS2Rust_KnownIssue` | generated types of `s2energy-messaging` |

### Build and platform constraints (harness, no test marker)

* `s2energy-connection` only builds on Unix: `pairing/server.rs` uses
  `tokio::net::unix::pipe::Receiver`. On Windows the harness builds and runs the S2 Connect drivers
  inside WSL; the message-layer driver (`s2energy-messaging`) builds natively everywhere.
* Its mDNS dependency `zeroconf-tokio` binds Avahi (Linux, needs `libavahi-client-dev`) or
  Bonjour (`bonjour-sys`, needs libclang for bindgen and the Apple Bonjour SDK on Windows). The
  harness replaces `zeroconf-tokio` with a stub (`tools/s2-rust-harness/stubs/zeroconf-tokio`)
  through `[patch.crates-io]`; discovery is not under test.
* The announced S2 version is `0.0.2-beta` (`s2energy_messaging::s2_schema_version()`), parsed
  as semver; `initialize_as_rm` checks the CEM's `selected_protocol_version` as a semver
  requirement, which a value like `v1.0.0` would not satisfy. Not exercised: the S2 Connect
  sessions of the tests carry no `Handshake`.

### Observation from reading the code (not tested)

* `S2Connection::initialize_as_rm` treats a `ReceptionStatus` that arrives before the CEM's
  `Handshake` as an unexpected message and fails the handshake, although the RM's own `Handshake`
  is normally acknowledged first. WWCP S2's plain-mode CEM sends its `Handshake` at connect time,
  which makes the usual order harmless, but the plain mode is not part of the s2-rust tests
  (s2-rust has no plain WebSocket transport any more).

### Confirmed to work

* 34 of the 36 messages survive a round trip through the serde data model of s2-rust (all but
  R6). Both implementations reject non-UUID identifiers, naive timestamps, unknown message types,
  missing and additional properties and unknown enumeration values.
* The HMAC-SHA256 core of the challenge-response function is identical once both sides use the
  ASCII bytes of the token (`RustChallengeResponseTests.LAN_WithASCIITokenBytes_TheHMACCoresAgree`).
  The drivers hand s2-rust the ASCII bytes through its `PairingToken(Box<[u8]>)` constructor.
* LAN pairing of the WWCP S2 `PairingClient` with the s2-rust pairing server over TLS
  (`RustPairingTests.WWCPPairingClient_PairsWithTheS2RustPairingServer_LAN`): both sides end with
  the same access token, the communication roles are right, the `initiateSessionUrl` is stored,
  and the `certificateFingerprint` s2-rust announces is the fingerprint of its self-signed
  certificate, which WWCP S2 stores for pinning.
* Session initiation with access token rotation, the WebSocket session and S2 messages on it
  (`ResourceManagerDetails`, `SelectControlType`, the FRBC system description, an
  `FRBC.Instruction` and its `InstructionStatusUpdate`), and unpairing in **both** directions
  (`RustSessionInitiationTests`): the WWCP S2 `SessionInitiationClient` against the s2-rust
  communication server, and the s2-rust communication client against the WWCP S2
  `SessionInitiationServerAPI` and `S2WebSocketServer`, the latter with the real self-signed LAN
  certificate WWCP S2 issues (`SelfSignedCA`), which rustls accepts as an end entity because
  Hermod sets no CA bit on server certificates. (A certificate with BasicConstraints CA:TRUE is
  rejected by rustls with `CaUsedAsEndEntity`, as an earlier harness certificate showed.)
* Every message on the wire in those sessions is schema valid and gets exactly one
  `ReceptionStatus`.

## s2auth 0.1.1

The Python implementation of S2 Connect pairing and session initiation (a client library and
a FastAPI reference server; no S2 communication server). Tested through the drivers of
`tools/s2auth-harness`: as an RM pairing client against the WWCP S2 pairing server, and with
the WWCP S2 clients against its reference server. A1 to A4 were found in 0.1.0; 0.1.1
(`a733abf`, "Client sd") fixed A3, half of A4, and brought A5. 0.1.2 (`d6cb440`) treats the
`pairingAttemptId` as an opaque string and advertises `_s2connect._tcp` for DNS-SD; A1, A2, A4
and A5 are unchanged, also in `29424c8`, which adds QR codes for pairing.

### Known issues

| # | Finding | Test | Where in s2auth |
|---|---|---|---|
| A1 | The client posts `initiateSession` (and `unpair`) to its *pairing* URL instead of the `initiateSessionUrl` it received in the connection details. Against a WWCP S2 CEM, whose session initiation API is served under `/connection/`, it gets 404 from the pairing API; and since Hermod does not mount two APIs under one path, an s2auth client cannot initiate a session with WWCP S2 at all. | `S2AuthSessionInitiationTests.S2AuthClient_InitiatesASessionWithTheWWCPServer` | `src/s2auth/client/pairing_core.py` (`connect`, `unpair`: `f'{pairing_uri}/initiateSession'` with `pairing_uri = details["pairing_server_url"]`) |
| A2 | The client uses the pairing *target* as the server node identification and never stores the `serverNodeDescription.id` it received. After pairing by alias, `connect` fails with `ValueError` (`UUID("CEM1")`) before any request is made. | `S2AuthSessionInitiationTests.S2AuthClient_PairedByAlias_CannotInitiateASession` | `pairing_core.py` (`s2_node_id = pairing_s2_node_id …`; `connect`: `NodeId(UUID(pairing_s2_node_id))`) |
| A4 | `confirmAccessToken` of the reference server does not activate the pending access token. Since 0.1.1 it answers at the announced `initiateSessionUrl` with the `WebSocketCommunicationDetails` (the `websocketUrl` is the `CEM_URL` setting), but it validates and rotates the token on the snapshot `list_contexts` returns (`model_copy(deep=True)`) and never stores it: the server keeps expecting the previous token, and a second session initiation with the rotated one is refused — with 500, because the reference server maps no exception to a response (`InvalidAccessTokenError` should be a 401). Masked by this and read in the code only: were the activation stored, the `ClientState.CONNECTION_INITIATED` it sets would fail the `state != PAIRED` check of the next `initiateSession` (`PairingNotCompleteError`). In 0.1.0 `confirmAccessToken` was a no-op on the pairing API (200 without the details). `unpair` and `postConnectionDetails` are still no-ops. **Consequence for WWCP S2**: its client activates the rotated token after the 200 of `confirmAccessToken`, as specified; against s2auth 0.1.1 the next session initiation fails (`RetryLater` on the 500). | `S2AuthSessionInitiationTests.WWCPClient_InitiatesASessionWithTheS2AuthServer` | `src/s2auth/reference/server/connection.py` (`post_confirm_access_token`: `storage.list_contexts`), `src/s2auth/server/context.py` (`list_contexts`), `src/s2auth/server/connection_initiation.py` (`validate_access_token`, `initiateConnection`), `src/s2auth/reference/server/pairing.py` (`unpair`, `post_connection_details`: `pass`) |
| A5 | The reference server always sends `certificateFingerprint` in the connection details, and an empty map (`{}`) when it has no fingerprint to give — in every WAN pairing. S2 Connect 1.0.0 (`ConnectionDetails.certificateFingerprint`, `s2-connect-pairing.yml`): "The key "SHA265" must always be provided" (sic, SHA256); the map is optional, but not empty. WWCP S2 refuses the connection details (`InvalidResponse` at `requestConnectionDetails`) and ends the attempt with `finalizePairing`. **Consequence for WWCP S2**: no WAN pairing with an s2auth 0.1.1 server (LAN pairings carry the fingerprint and pass). | `S2AuthPairingTests.WWCPPairingClient_PairsWithTheS2AuthPairingServer_WAN` | `src/s2auth/server/pairing.py` (`handle_client_response`: `certificate_fingerprint = {}`) |

### Behaviour WWCP S2 has to account for (no defect, no test marker)

* The reference server validates its own node identification as UUID **version 4**
  (`Settings.server_s2_node_id: UUID4`); WWCP S2 generates version 7 identifications
  (`Node_Id.NewRandom`). Client node identifications are plain UUIDs, so WWCP S2's ids are
  accepted in `requestPairing`; the tests give the s2auth server a version 4 id.
* The pairing token of the reference server is one-time (`DEFAULT_PAIRING_TOKEN`, consumed by
  the first unknown client, TTL 300 s); the driver has a `set_token` command for further
  attempts. The alias of its pairing node must have 8 to 12 characters, and the target a
  client names (`nodeId`/`nodeIdAlias`) is not checked against it.
* `supported_s2_versions` defaults to `["v1"]` on both sides; the tests pass WWCP S2's
  `v1.0.0`, otherwise `initiateSession` ends with `IncompatibleS2MessageVersions`.
* The client persists its pairing state in SQLite through SQLAlchemy by default; the driver
  substitutes an in-memory `ConnectionStore`. The reference `server` entry point binds port
  8000 with auto-reload and reads its console for a key press; the driver assembles the
  same FastAPI application itself.
* Since 0.1.1 `confirmAccessToken` asserts that the `CEM_URL` setting is given (an unset one
  ends in 500) and returns it as the `websocketUrl`. The reference server serves no WebSocket;
  the driver sets `wss://<host>:<port>/websocket/` (option `--websocket-url`), which is never
  connected to. The driver also reports the 500 of an exception s2auth does not map to a
  response, which its request middleware would otherwise not see.

### Confirmed to work

* Pairing in both directions and both deployments (`S2AuthPairingTests`): the s2auth RM
  client against the WWCP S2 pairing server (by alias and by node id) and the WWCP S2
  `PairingClient` against the s2auth reference server (WAN up to the connection details since
  0.1.1, see A5). The LAN formula with the SHA-256
  fingerprint of the leaf certificate (s2auth takes it from the TLS connection, WWCP S2 from
  its endpoint) and the WAN formula with the domain name agree, both sides end with the same
  access token, the communication roles are right, and s2auth receives WWCP S2's
  `initiateSessionUrl`.
* Wrong pairing tokens are detected on both sides at the first challenge response: s2auth
  stops after `requestPairing` with `VerificationError`; the WWCP S2 client never requests
  the connection details and reports the failure with `finalizePairing`.
* Session initiation at the announced `initiateSessionUrl` (`…/connection/`), since 0.1.1:
  `initiateSession` accepts WWCP S2's bearer token and answers with a rotated token and the
  negotiated version, and `confirmAccessToken` answers with the `WebSocketCommunicationDetails`
  (the step before A4). Fixed in 0.1.1 (`a733abf`), as A3 of 0.1.0: the connection
  initiation API had no `initiateSession` operation (it was called `initiateConnection` and
  read the token from an `accessToken` header), so the WWCP S2 client got 404 there.

## The ElaadNL CEM library (resflex-open-s2-hems-connector, `c12c857`)

`s2_cem_lib`, the CEM of the open reference implementation of the ElaadNL Residential
Flexibility initiative: S2 Connect pairing, session initiation and long polling of its own on
aiohttp, the S2 messages from s2-python, PEBC as its only control type. Tested through
`tools/resflex-harness/resflex_cem.py`, which wires the library's `S2CemApp` the way its
standalone engine (`cem_engine/run.py`) does, with the WWCP S2 `PairingClient` and
`SessionInitiationClient` as the RM (`ResflexCEMTests`).

### Known issues

| # | Finding | Test | Where in resflex-open-s2-hems-connector |
|---|---|---|---|
| E1 | A failed pairing attempt leaves the RM paired. `requestPairing` stores the client as a paired node with an access token (and persists it) before either challenge has been answered, and `finalizePairing` ignores `success: false`. S2 Connect 1.0.0, "Interruption of the process": a pairing attempt that is not completed successfully is a failed attempt. With a wrong token the WWCP S2 client reports the failure with `finalizePairing`, and the CEM still lists the RM as paired. | `ResflexCEMTests.WWCPPairingClient_WithAWrongPairingToken_IsRejected` | `s2_cem_lib/pairing/views.py` (`RequestPairingView`: `server.paired_nodes[client_node_id] = node` and `save_paired_nodes` before the HMAC exchange; `FinalizePairingView` only deletes the attempt) |
| E2 | The access token the RM receives in the connection details is never persisted. `requestPairing` persists a first token, `requestConnectionDetails` replaces it in memory with the one it sends, without saving. A CEM restarted between pairing and the first session — which persists the rotated token — answers `initiateSession` with 401: the pairing is lost on the CEM side, the RM is told to re-pair. | `ResflexCEMTests.WWCPResourceManager_ConnectsAfterARestartOfTheResflexCEM` | `s2_cem_lib/pairing/views.py` (`RequestConnectionDetailsView`: `node.access_token = access_token` without `save_paired_nodes`) |
| E3 | `finalizePairing` is accepted in any order. A client that confirms the pairing (`success: true`) right after `requestPairing`, without having requested the connection details, gets 204. S2 Connect 1.0.0, "Invalid interactions": a request in the wrong order (the example given is exactly this one) must be answered with 400, and the attempt is failed. Together with E1 the RM stays paired at the CEM with an access token it never received. | `ResflexCEMTests.ResflexCEM_RejectsFinalizePairingBeforeTheConnectionDetails` | `s2_cem_lib/pairing/views.py` (`FinalizePairingView`: parses the body, neither reads `success` nor checks which requests preceded it, deletes the attempt, 204) |
| E4 (security) | An unauthenticated `requestPairing` evicts an established pairing. The HMAC challenge-response — the proof that the client knows the pairing token — is verified only at `requestConnectionDetails`; `requestPairing` already closes the node's active WebSocket, builds a new paired node with a new access token and persists it. A party that only repeats the victim's node identification (the CEM advertises its node description under `/pairing/nodes`; it is not secret) therefore cuts the running RM's session and replaces its token, and the legitimate RM can no longer initiate a session — a remote denial of service against an established pairing, without token knowledge. Same root cause as E1. **Reported privately per the library's SECURITY.md (GitHub private advisory / `foss@elaad.nl`), not as a public issue.** | `ResflexCEMTests.ResflexCEM_UnauthenticatedRequestPairingEvictsAnEstablishedPairing` | `s2_cem_lib/pairing/views.py` (`RequestPairingView`: the "Re-pairing: clean up stale connections" branch closes `old_ws`, then `server.paired_nodes[client_node_id] = node` and `save_paired_nodes`, all before the HMAC response is verified) |

### Behaviour WWCP S2 has to account for (no defect, no test marker)

* The CEM supports only the S2 message version `0.0.2-beta` (`run.py`:
  `supported_s2_message_versions=["0.0.2-beta"]`, as the driver configures it). A WWCP S2 node
  that offers only `v1.0.0` (the `HostedNode` default) gets `IncompatibleS2MessageVersions` at
  `requestPairing`; the tests' RM offers `Version.S2JSONVersions` (`v1.0.0` and `0.0.2-beta`),
  and the session runs on `0.0.2-beta`.
* The `initiateSessionUrl` of the connection details has no trailing slash
  (`https://host:port/api/s2_pebc/connection`). S2 Connect does not require one there (D5
  below); WWCP S2 required it until `1ad982f` and failed the pairing after
  `requestConnectionDetails`, and now completes it.
* Both APIs live under `/api/s2_pebc/` (`/api/s2_pebc/pairing/`, `/api/s2_pebc/connection/`,
  the WebSocket at `/api/s2_pebc/ws`), which the pairing URL and the connection details
  announce.
* The CEM ignores the pairing target (`nodeId`/`nodeIdAlias`) of `requestPairing`; the tests
  pair by node identification. Dynamic pairing tokens are 6 letters and digits, valid 5
  minutes; the tests use a fixed token (the engine's `--pairing-token`).
* `s2_cem_lib/pyproject.toml` would install the library's subpackages at the top level, so it
  is imported from the submodule, as `run.py` does. Its dependencies (s2-python from
  `libs/s2-python`, aiohttp, zeroconf) live in `.venv-resflex`; it requires Python 3.13.

### Observation from reading the code (not tested)

* In the WAN deployment the HMAC is bound to `self.request.host`, which includes the port when
  the client's `Host` header has one. S2 Connect describes `D` as "the domain name of the HTTPS
  server, including subdomains" (e.g. `pairing.s2.example.com`); WWCP S2 leaves the port out.
* `postConnectionDetails` verifies the challenge but discards the connection details.
* The `Handshake` handler selects the CEM's newest version even when the RM offers none it
  supports. Not exercised: the S2 Connect sessions of the tests carry no `Handshake`.

### Confirmed to work

* Pairing over TLS in the LAN deployment: the LAN formula with the SHA-256 fingerprint of the
  leaf certificate agrees on both sides, the WWCP S2 client receives the CEM's node
  description and session initiation URL, and the three requests of a pairing client are
  answered with 200, 200 and 204.
* A wrong pairing token is detected at the first challenge response by the WWCP S2 client,
  which reports it with `finalizePairing` (see E1 for what the CEM keeps).
* Session initiation with access token rotation (`initiateSession`, `confirmAccessToken`):
  the token confirmed by the WWCP S2 client is the one the CEM persists, and the WebSocket at
  the announced URL accepts the communication token.
* A PEBC session on it: the CEM acknowledges the `ResourceManagerDetails` and selects PEBC,
  stores the `PEBC.PowerConstraints` of the WWCP S2 RM, sends a `PEBC.Instruction` that refers
  to them, and acknowledges the RM's `InstructionStatusUpdate` (NEW) with `ReceptionStatus`
  OK. Every message on the WWCP S2 side validates against the schemas.
* Unpairing by the RM (`/connection/v1/unpair`, 204): the CEM drops and persists the pairing.

## The S2 documentation (structured-documentation, main)

`libs/s2-documentation/structured-documentation/*.toml` documents the data model, one file
per message, object and enumeration, and is the source the data model reference of the
website (and s2-rust) is generated from. Held against the S2 JSON v1.0.0 schemas and WWCP
S2's types (`S2DocumentationTests`):

| # | Finding | Test |
|---|---|---|
| D1 | There is no entry for the v1.0.0 message `DDBC.PresentDemandStatus`. | `EveryDocumentedMessage_HasASchemaAndASample` |
| D2 | `DDBC.SystemDescription` is documented with a `present_demand_rate` field that v1.0.0 does not have — the older shape s2-python (P2) and s2-rust (R6) implement. | `DocumentedFields_AreTheSchemaProperties` |
| D3 | `RevokableObjects` lists `DDBC.AverageDemandRateForecast`, `FRBC.FillLevelTargetProfile`, `FRBC.LeakageBehaviour` and `FRBC.UsageForecast`, which the v1.0.0 enumeration does not have. | same |
| D4 | `DDBC.ActuatorDescription`, an object inside `DDBC.SystemDescription`, carries a `sent_by` entry as if it were a message. | `EveryDocumentedMessage_HasASchemaAndASample` |

Everything else agrees: the 36 messages, the fields and their optionality of every documented
object, the values of every other enumeration; and WWCP S2 accepts every documented
enumeration value the schemas have.

And in the S2 Connect 1.0.0 text (`discovery-pairing-authentication.md`):

| # | Finding | Test |
|---|---|---|
| D5 | The trailing slash of a base URL is a "must" only for the pairing URL ("Pairing URL"), the `longpollingUrl` and the `pairingUrl` of the WAN endpoint registry. The `initiateSessionUrl` is "the base URL for the connection process (does not include the version number)", and only the example of the session initiation (`https://hostname.local/connection/`) has a slash. WWCP S2 applied the pairing URL rule to it until `1ad982f`; the ElaadNL CEM sends none. Not a defect of either, but a rule the text should state once for every base URL. | `ResflexCEMTests.WWCPPairingClient_PairsWithTheResflexCEM_LAN`, `PairingDTOTests.ConnectionDetails_CompletesTheTrailingSlashOfTheInitiateSessionUrl` (WWCP_S2Tests) |

## Hermod (the WebSocket client on Linux) — fixed

Found by the first Linux leg of the CI (reproduced in WSL, pinned down with strace: the
upgrade request left the client as `GET / HTTP/1.1\n…`). Both are fixed in Hermod, with
regression tests — H2 in `483eb54` ("HTTP: end the request and status lines with CRLF on
every platform", which also covers the status line of Hermod's HTTP *servers* and their
Connection/Transfer-Encoding rewriting), H1 in `3d92759` ("WebSocket: Connect returns as soon
as the connection attempt has ended") — and the Hermod pin here is `3d92759`. The
platform-conditional `Interop.KnownIssue` markers the "WWCP RM → s2-python CEM" fixture
carried in the meantime are gone; the whole suite passes on Linux now. Kept as the record of
what the Debian leg found on its first day.

| # | Finding (as found, Hermod `368fa17`) | Test | Where in Hermod |
|---|---|---|---|
| H1 | `WebSocketClient.Connect` waits for the whole request timeout (10 minutes by default) when its networking task ends without a response: after an exception it closes the connection, leaves the loop (no reconnect policy) and never assigns `waitingForHTTPResponse`, so the caller polls until the timeout and gets a synthetic 400 "Timeout of … seconds reached!!!". Every failed upgrade costs the full timeout; the fixtures pass a 10 s timeout for that reason. | `PythonCEMAgainstWWCPRMTests` (all tests, Linux) | `HTTP1/WebSocket/Client/WebSocketClient.cs` (`Connect`: the `while (waitingForHTTPResponse is null && ts + RequestTimeout > Timestamp.Now)` loop after the `Task.Run`) |
| H2 | `HTTPRequest.Builder` joins the request line and the header fields with `Environment.NewLine`, so on Linux the upgrade request starts with `GET / HTTP/1.1\n` — a bare line feed where RFC 7230 requires CRLF (the header fields keep their CRLF). s2-python's `websockets` server rejects it ("line without CRLF") and closes the connection; with H1 the client then waits for its timeout. **Consequence for WWCP S2**: `S2WebSocketClient` (and every Hermod client request built through the builder) cannot connect to a strict server from Linux; the WWCP S2 → s2-python sessions of the suite are known issues on Linux until Hermod is fixed. | `PythonCEMAgainstWWCPRMTests` (all tests, Linux) | `HTTP1/Request/HTTPRequestBuilder.cs` (`EntireRequestHeader => $"{HTTPRequestLine}{Environment.NewLine}{ConstructedHTTPHeader}"`) |

## Keeping this file current

When a submodule is bumped, run the suite: a known-issue test that turns into a failure means
the upstream behaviour changed; remove its `Interop.KnownIssue` marker, move the finding to
"Confirmed to work" here and note the version. The `upstream-drift.yml` workflow runs the suite
against the upstream default branches of s2-python, s2-rust, s2auth and
resflex-open-s2-hems-connector, and the specification
tests against those of s2-json, s2-connect and s2-documentation, every night, so such a change
shows up there first, before any pin is bumped. A Hermod or Styx defect found here is fixed
there and the pin bumped (H1 and H2 were); until then its tests carry a marker, evaluated on
the platform where the defect shows.
