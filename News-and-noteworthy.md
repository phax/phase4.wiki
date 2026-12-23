## Releases

v5.0.0 - work in progress
* All AS4 `*HttpClientSettings` classes now derive from the new class `Phase4HttpClientSettings`, which disables the cookie management of the HTTP client, because AS4 is stateless.
  A long living HTTP client otherwise keeps sending outdated cookies, that some firewalls answer with unexpected responses.
  `BasicHttpPoster.createDefaultHttpClientFactory ()` uses it as well.
  The CRL downloads (`Phase4PeppolCRLHttpClientSettings`, `DBNAllianceCRLDownloader` and `HREDeliveryCRLDownloader`) keep using cookies.
  Cookies can be enabled again via `setCookieManagementEnabled (true)`.
  See [phoss-ap#160](https://github.com/phax/phoss-ap/issues/160)
* Requires at least ph-web 11.5.3
* Added `ESmpLookupErrorCode` and `Phase4SMPException.getErrorCode()` / `isNegativeAnswer()`, so that callers can tell a missing SMP registration (`NO_SERVICE_METADATA`, `NO_MATCHING_ENDPOINT`) apart from an unusable SMP (`SMP_UNAVAILABLE`) without evaluating the exception message.
  The constructors of `Phase4SMPException` without an error code were removed (they are deprecated in 4.9.4).
  See [phoss-ap#158](https://github.com/phax/phoss-ap/issues/158)
* `CAS4Version` now reads the version via `BuildVersionInfo` from ph-commons
* Requires at least ph-commons 12.9.3
* Every outgoing AS4 request now carries an HTTP `Accept` header: `application/soap+xml, multipart/related, */*;q=0.1` for SOAP 1.2 and `text/xml, multipart/related, */*;q=0.1` for SOAP 1.1.
  Certain web application firewalls (e.g. OWASP CRS rule `920300`) flag requests without an `Accept` header.
  An `Accept` header set by the caller via the HTTP customizer takes precedence; the `Accept` header is never quoted.
  See [#422](https://github.com/phax/phase4/issues/422)
* Removed `IHttpPoster.isQuoteHttpHeaders()` / `setQuoteHttpHeaders(boolean)` and `BasicHttpPoster.DEFAULT_QUOTE_HTTP_HEADERS` (breaking change). HTTP header values are never quoted any more.
  Quoting was always disabled by default, because it breaks the multipart `Content-Type` header of MIME messages and some receivers (e.g. Oxalis) reject quoted header values
* The NRR (`NonRepudiationInformation`) of a received AS4 Receipt is now validated strictly by default: if it does not match the DSig references of the sent UserMessage, `sendMessageAndCheckForReceipt` returns `INVALID_SIGNAL_MESSAGE_RECEIVED` instead of `SUCCESS`.
  Until now the mismatch was only logged.
  Use the new configuration property `phase4.outgoing.strict.receiptnrr` (default `true`) or the builder method `strictReceiptNrr(false)` to return to the lenient behaviour.
  Also, every sent reference must now be matched by exactly one received reference, so that duplicate received references can no longer cover up a missing one.
  See [#424](https://github.com/phax/phase4/issues/424)
* Values controlled by the remote party (e.g. AS4 message ID, PartyId, Service, Action, Content-ID, SBDH/XHE values, SOAP Fault texts of the response) are now escaped before they are logged (`\r`, `\n`, `\t` and `\uXXXX` for other control characters), using `LogEscapeHelper` from ph-commons 12.9.3.
  This prevents forged log entries (log injection, CWE-117).
  The values sent on the wire are not changed.
  See [#425](https://github.com/phax/phase4/issues/425)
* The JSON and XML representations of `Phase4PeppolSendingReport`, `Phase4DBNAllianceSendingReport` and `Phase4HREdeliverySendingReport` now contain the IDs of the C3 certificate check result and of the AS4 sending result instead of the Java enum constant names (e.g. `success` instead of `SUCCESS`, `transport-error` instead of `TRANSPORT_ERROR`, `valid` instead of `VALID`).
  Consumers that evaluate these values must be adapted.
* `MessageHelperMethods.setCustomMessageIDSuffix` and `getCustomMessageIDSuffix` are now thread-safe
* `MetaAS4Manager.setFactory` / `getFactory` / `getTimestampMgr` and `AS4ResourceHelper.setTempDir` / `getTempDir` are now thread-safe
* Fixed a race condition in `AS4CryptoFactoryInMemoryKeyStore.getCrypto` (and therefore `AS4CryptoFactoryConfiguration`): when called concurrently for the first time, another thread could get the WSS4J `Crypto` instance before its key store and trust store were set
* Removed the undocumented test-only configuration property `as4.internal.no.custom.content.in.receipt`. Receipts now always contain the phase4 marker and, without non-repudiation information, the original UserMessage
* Added the `AS4Configuration` constants `PROPERTY_PHASE4_DEFAULT_PROFILE`, `PROPERTY_PHASE4_PROFILE_LEGACY`, `PROPERTY_PHASE4_DUMP_PATH`, `PROPERTY_PHASE4_ENDPOINT_ADDRESS`, `PROPERTY_PHASE4_ERRORMSG_INCLUDE_STACKTRACES` and `PROPERTY_PHASE4_COMPATIBILITY_DOMIBUS` (with the respective `DEFAULT_` constants) for configuration properties that had none
* Added `AS4CryptoFactoryInMemoryKeyStore.setCACertsPassword(String)` / `getCACertsPassword()` to use a Java runtime trust store (cacerts) whose password is not `changeit`. It is only used if no trust store is configured
* (Peppol) Added the class `AS4PeppolConfiguration` (in `phase4-profile-peppol`) with constants and getters for the configuration properties `phase4.peppol.inbound.reject-on-non-compliance` and `phase4.peppol.inbound.check-seat-id`
* Fixed a race condition in the phase4 Peppol server webapp: when several outgoing HTTP clients were created at the same time on startup, the configured outbound HTTP proxy could be skipped for some of them
* `AS4RawResponseConsumerWriteToFile.setFileOpenCallback` is now annotated `@Nullable`, as documented
* The build now runs the forbidden-apis checks
* Added the missing thread-safety annotations (`@Immutable`, `@ThreadSafe`, `@NotThreadSafe`) to public classes and the missing `@ReturnsMutableCopy` / `@ReturnsMutableObject` annotations to methods returning collections or arrays

v5.0.0-rc1 - 2026-11-30
* Requires Java 21 as the minimum version
* Added AS4 **Multi-Hop Endpoint** support in the new submodule `phase4-multihop`.
  It implements the Multi-Hop Endpoint Conformance Clause of the AS4 Profile (section 6.6, referencing section 4) on top of ebMS3 Part 2 Advanced Features section 2:
  sending a User Message through an I-Cloud with the `nextmsh` SOAP role/actor attribute, answering such a message with a Receipt or Error that carries `wsa:To`, `wsa:Action` and `ebint:RoutingInput`, receiving routed signals synchronously and asynchronously, callback Receipts for pulled User Messages, and recognition of the ebMS errors `EBMS:0020` to `EBMS:0023`.
  The ebMS *Intermediary* conformance clause is explicitly not implemented.
  See [[Multi-Hop]] for details and for the limitations.
* Added a new extension point `IAS4ResponseSignalCustomizer` on `AS4RequestHandler`.
  It is invoked for every outgoing Receipt and Error after the SOAP document was created and before it is signed, and it receives the per-response signing parameters.
  Until now there was no way to add a SOAP header element to a response signal and have it covered by the signature.
* Added a new SPI `IAS4SoapHeaderElementProcessorRegistrarSPI` to register additional `ISoapHeaderElementProcessor` implementations in the default registry.
  Until now, a SOAP header element unknown to phase4 that carries `mustUnderstand` always led to the rejection of the whole message, and the registry could not be extended from the outside.
* Added a new SPI `IAS4IncomingSignalMessagePModeProviderSPI` to resolve the PMode of an incoming standalone Receipt or Error.
  This fixes a real gap: a **signed** standalone Receipt or Error could not be processed by the AS4 servlet at all, because no PMode could be determined and the signature verification requires one.
  Unsigned standalone signals were never affected.
* Added the possibility to process incoming duplicate messages again ([#371](https://github.com/phax/phase4/issues/371)).
  The new configuration property `phase4.incoming.duplicate.handling` replaces the boolean `phase4.incoming.duplicate.returnerror` (which is deprecated, but still evaluated with a warning if the new property is not configured) and supports `error` (return `EBMS:4001`, the default), `dismiss` (no SPI invocation, usual Receipt) and `process` (invoke the SPIs again, usual Receipt).
  Also available as the enum `EAS4IncomingDuplicateHandling`, via `AS4Configuration.getIncomingDuplicateHandling()` and per request handler via `AS4RequestHandler.setIncomingDuplicateHandling(...)`.
  The SPIs can detect a duplicate via the new method `IAS4IncomingMessageState.isDuplicate()`.
  See [[Migrations]] for the migration of the old property.
* An incoming AS4 ping message is no longer passed to the SPIs, if errors occurred before or if it is a dismissed duplicate, even if the AS4 profile wants ping messages to be passed to the SPIs
* Added `AbstractAS4Message.getMessaging()` so that an `IAS4ClientBuildMessageCallback` can modify the `eb:Messaging` element before the SOAP document is created
* Removed the client side validation of outgoing business documents and with it the dependencies on phive and phive-rules.
  Removed the methods `validationRegistry`, `validationConfiguration` and `disableValidation` from `Phase4PeppolSender.PeppolUserMessageBuilder` as well as the classes `Phase4PeppolValidation`, `IPhase4PeppolValidationResultHandler`, `Phase4PeppolValidatonResultHandler` and `Phase4PeppolValidationException`.
  Removed the methods `validationConfiguration` and `disableValidation` from `Phase4HREdeliverySender.HREDeliveryUserMessageBuilder` as well as the classes `Phase4HREdeliveryValidation`, `IPhase4HREdeliveryValidationResultHandler`, `Phase4HREdeliveryValidatonResultHandler` and `Phase4HREdeliveryValidationException`.
  The business document must be validated by the caller before sending it.
* Removed all elements that were deprecated for removal - see [[Migrations]] for the full list and the replacements
* Removed the support for the configuration files `phase4.properties` and `private-phase4.properties` - use `application.properties` or `private-application.properties` instead
* Renamed `IAS4SignalMessageConsumer` to `IAS4IncomingSignalMessageConsumer`, `IAS4UserMessageConsumer` to `IAS4IncomingUserMessageConsumer` and `IAS4RetryCallback` to `IAS4OnRetryCallback`
* Renamed the `AS4IncomingHandler` methods `processEbmsMessage`, `parseSignalMessage`, `parseUserMessage` and `parseUserOrSignalMessage` to `processIncomingEbmsMessage`, `parseIncomingSignalMessage`, `parseIncomingUserMessage` and `parseIncomingUserOrSignalMessage`
* Renamed the constants `CAS4.ORIGINAL_SENDER` and `CAS4.FINAL_RECIPIENT` to `CAS4.MESSAGE_PROPERTY_ORIGINAL_SENDER` and `CAS4.MESSAGE_PROPERTY_FINAL_RECIPIENT`
* (Peppol, HR eDelivery, DBNAlliance) Removed "SBDH" resp. "XHE" from the names of the identifier factory members of the receiver configurations, e.g. `getIdentifierFactory()` instead of `getSBDHIdentifierFactory()`
* (Peppol, HR eDelivery, DBNAlliance) Replaced the boolean flag for the revocation check of the incoming AP signing certificate with the revocation check mode - use `ERevocationCheckMode.NONE` to disable the revocation check.
  The validity and the trust chain of the AP signing certificate are now always checked.
  HR eDelivery and DBNAlliance got the configurable AP revocation check mode that Peppol already had.
* Removed the configuration property `phase4.http.response.accept.allstatuscodes` - all HTTP response status codes are always processed
  * Removed the class `AS4SoapFaultException`, because it was only thrown if the property was disabled
* The configuration property `phase4.incoming.security.enforcepmode` is now `true` by default
* Added the configuration property `phase4.outgoing.response.maxsize.bytes` to limit the size of the HTTP response to an outgoing message that is read into memory.
  The default is 100 MB.
  A larger response leads to the new `AS4HttpResponseTooLargeException`, which is never retried.
  Added `GenericAS4HttpResponseHandler.getEntityBytes(...)` and `getEntityString(...)`, which replace the deprecated `EntityUtils.toByteArray(HttpEntity)` and `EntityUtils.toString(HttpEntity)` and, unlike `EntityUtils.toByteArray(HttpEntity, int)` and `EntityUtils.toString(HttpEntity, int)`, never silently truncate the response
* Added `IAS4Profile.getIncomingSignatureRequirement()` and `getIncomingEncryptionRequirement()` so that an AS4 profile can require or forbid the signature and the encryption of incoming UserMessages.
  This is checked centrally in `AS4IncomingHandler` and cannot be disabled via configuration.
  (Peppol, DBNAlliance, HR eDelivery) The respective checks were moved from the message processor SPIs to the profile definition, and a violation is now reported as `EBMS:0103` instead of `EBMS:0101` / `EBMS:0102`
  (BDEW) The BDEW profile now requires the signature and the encryption of incoming UserMessages as well - previously it made no statement
* (Peppol) A mismatch between the AS4 `CollaborationInfo/Service` resp. `CollaborationInfo/Action` and the SBDH process resp. document type identifier now rejects the incoming message with `EBMS:0004` instead of logging a warning
* The default key store and trust store type is now `PKCS12` instead of `JKS`
* (DBNAlliance, HR eDelivery) Added the servlets `Phase4DBNAllianceAS4Servlet` and `Phase4HREDeliveryAS4Servlet` that, like `Phase4PeppolAS4Servlet`, only accept signatures that are based on a certificate
* Added the missing test key store of `phase4-multihop` to the repository, so that its tests also run on CI
* Added a security policy (`SECURITY.md`) and the new Wiki page [[Security Hardening]]
* Updated to peppol-reporting 5.0.0
  * Added the builder method `peppolReportingBackend(IPeppolReportingBackend)` to `Phase4PeppolSender.AbstractPeppolUserMessageBuilder`, so that `createAndStorePeppolReportingItemAfterSending` uses a long-living backend.
    If no backend is set, a temporary backend is created and closed for each stored item, and a warning is logged.
  * `createAndStorePeppolReportingItemAfterSending` stores the reporting item with the effective AS4 message ID as the item ID (truncated to 64 characters).
    The new method `getEffectiveMessageID()` returns the effective AS4 message ID after sending.
  * `phase4-peppol-server-webapp` creates the Peppol Reporting backend once on startup and closes it on shutdown (class `AppReportingBackend`)
* Incoming payloads of Peppol, HR eDelivery and DBNAlliance are no longer held in memory (issue #414).
  The SBDH resp. XHE is read with a streaming parser, all checks are performed before the handler is invoked, and the handler gets a new object that reads the payload again on demand.
  In a test, a 256 MB SBD (GZIP compressed) passed all Peppol checks and was streamed to the handler with a 64 MB heap; the previous implementation ran out of memory with 1 GB.
  * The new interface `IAS4IncomingDocument` and the classes `AS4IncomingDocument` and `AS4IncomingJAXBDocument` (package `com.helger.phase4.incoming`) give access to an incoming payload that can be read multiple times
  * New classes `Phase4PeppolIncomingSBD`, `Phase4HREDeliveryIncomingSBD` and `Phase4DBNAllianceIncomingXHE`, passed to the respective handler SPIs.
    `Phase4DBNAllianceIncomingXHE` also reads the content of a single payload, without re-serialising it: `openPayloadTextReader`, `openPayloadBinaryStream` (Base64 decoded while reading), `openPayloadXMLStreamReader` and `getPayloadElement`
  * Added `AS4ReadErrorRecordingInputStream` to tell decompression failures apart from parse errors
  * See the new page [[Incoming Payload Streaming]] on how to read the payload in a handler
* Added tracing and metrics via [ph-telemetry](https://github.com/phax/ph-telemetry) ([#397](https://github.com/phax/phase4/issues/397)).
  Spans and metrics are created for incoming AS4 requests (`AS4RequestHandler`), for sending user messages (`sendMessageAndCheckForReceipt`), for each outgoing HTTP attempt and retry (`BasicHttpPoster`) and for SMP lookups (phase4-dynamic-discovery).
  Without a registered ph-telemetry backend (e.g. OpenTelemetry or Java Flight Recorder) everything is a no-op.
  Participant identifiers are never recorded.
  The names are available in the new class `CPhase4Telemetry`, the instruments in `Phase4Metrics`.
  See the new page [[Telemetry]] for the details.
* The internal WSS4J callback handler `AS4KeyStoreCallbackHandler` now only provides key passwords for the usages `DECRYPT` and `SIGNATURE` - all other password callbacks (e.g. for a WSS UsernameToken) are no longer answered
* Updated to ph-commons 12.9.0 and peppol-commons 13.4.0

v4.9.4 - work in progress
* All AS4 `*HttpClientSettings` classes now derive from the new class `Phase4HttpClientSettings`, which disables the cookie management of the HTTP client, because AS4 is stateless.
  A long living HTTP client otherwise keeps sending outdated cookies, that some firewalls answer with unexpected responses.
  `BasicHttpPoster.createDefaultHttpClientFactory ()` uses it as well.
  The CRL downloads (`Phase4PeppolCRLHttpClientSettings`, `DBNAllianceCRLDownloader` and `HREDeliveryCRLDownloader`) keep using cookies.
  Cookies can be enabled again via `setCookieManagementEnabled (true)`.
  See [phoss-ap#160](https://github.com/phax/phoss-ap/issues/160)
* Requires at least ph-web 11.5.3
* Added `ESmpLookupErrorCode` and `Phase4SMPException.getErrorCode()` / `isNegativeAnswer()`, so that callers can tell a missing SMP registration (`NO_SERVICE_METADATA`, `NO_MATCHING_ENDPOINT`) apart from an unusable SMP (`SMP_UNAVAILABLE`) without evaluating the exception message.
  The constructors of `Phase4SMPException` without an error code are deprecated.
  See [phoss-ap#158](https://github.com/phax/phoss-ap/issues/158)

v4.9.3 - 2026-11-27
* The internal WSS4J callback handler `AS4KeyStoreCallbackHandler` now only provides key passwords for the usages `DECRYPT` and `SIGNATURE` - all other password callbacks (e.g. for a WSS UsernameToken) are no longer answered

v4.9.2 - 2026-11-16
* Updated to WSS4J 4.0.3 - fixes [CVE-2026-115690](https://ws.apache.org/wss4j/advisories/CVE-2026-115690.txt)
* Updated to peppol-reporting 4.5.0
* The Peppol Reporting TSR and EUSR creation of `phase4-peppol-server-webapp` now aggregates the reporting items with `TSRReportingItemAccumulator` and `EUSRReportingItemAccumulator` while reading them from the backend, instead of collecting all items of the month in a list first

v4.9.1 - 2026-11-15
* Added the new submodule `phase4-bom` as a Bill of Materials containing all phase4 library artefacts.
  It should be imported instead of `phase4-parent-pom` - see [[Development]] for the details
* Fixed the SOAP Fault detection of the outgoing client for synchronous responses with a `multipart/related` Content-Type.
  Only the first MIME part (the SOAP document) is now checked, instead of parsing the whole MIME message as XML.
  This was a regression of v4.8.2.
  See [#417](https://github.com/phax/phase4/issues/417) and [#418](https://github.com/phax/phase4/pull/418) - thanks to @koes-soptim
* A response payload that is not XML no longer leads to an error being logged during the SOAP Fault detection of the outgoing client

v4.9.0 - 2026-11-11
* Requires at least ph-commons 12.6.0
* Updated to ph-web 11.5.0
* Updated to peppol-commons 13.2.2 - the HTTP `Retry-After` response header of SMP lookups is now limited (default 30 seconds, `SMPHttpClientSettings.setMaxRetryAfter`).
  If the SMP requests a longer waiting time, the lookup fails instead of blocking.
* Reworked the HTTP retry handling of outgoing messages, to only retry if a retry is feasible.
  See [#416](https://github.com/phax/phase4/issues/416)
  The guiding question is whether the request could have reached the server.
  The new class `HttpRetryClassifier` with the enum `EHttpRetryClassification` contains the decision logic.
    * Retried for any request (the request was never sent): connection refused, connect timeout, connection request timeout, no route to host and unknown host (by default only 1 retry, see `HttpRetrySettings.setMaxRetriesUnknownHost(int)`)
    * Retried only if replaying is safe: `NoHttpResponseException`, read timeout, closed or reset connections and all other `IOException`s
    * Never retried: SSL/TLS errors, HTTP protocol errors (including redirect errors), interrupted or aborted requests
    * HTTP status codes `408`, `425`, `429` and `503` are always retried, `500`, `502` and `504` only if replaying is safe, all others never.
      This is independent of the configuration property `phase4.http.response.accept.allstatuscodes`.
      Until now, with the default configuration, no retry happened based on the HTTP status code at all.
      On the last try, such a response is handled as before.
* Added the new property `HttpRetrySettings.replaySafe` (default `true`), because AS4 receivers detect duplicates based on the message ID.
* The HTTP response header `Retry-After` is now honoured (in seconds or as an HTTP date), if it is longer than the computed waiting time.
  If it exceeds `HttpRetrySettings.maxRetryAfter` (default 5 minutes), no retry happens.
* Added the new property `HttpRetrySettings.jitterFactor` (default `0` = no jitter) to randomly change the waiting time before a retry by up to the provided factor.
* Added the new property `HttpRetrySettings.maxDurationBeforeRetry` (default 5 minutes) to limit the increase of the waiting time via `retryIncreaseFactor`.
  The jitter is applied on top of the limited waiting time.
* The `retryIncreaseFactor` of `HttpRetrySettings` is now already applied to the second retry, as documented.
  Until now it was only applied from the third retry on.
* A received SOAP Fault with a `PERMANENT` disposition is never retried, also if `phase4.http.response.accept.allstatuscodes` is enabled (the default) and the HTTP status code would allow a retry.
  The sending terminates regularly in that case.
  For this, the new class `HttpRetryVeto` allows an HTTP response handler to veto the retry of the response it is handling.
* A received SOAP Fault with a `TRANSIENT` disposition is retried according to the HTTP status code of the response, independent of `phase4.http.response.accept.allstatuscodes`.
* Waiting before a retry can now be interrupted, which stops all retries.
* The HTTP response headers of `AS4ClientSentMessage` now only contain the headers of the last try.
  Until now the headers of all tries were accumulated.
* A SOAP Fault received on a previous try is no longer reported, if the last try succeeded without a SOAP Fault.
* Disabled the automatic retries of Apache HttpClient for all phase4 specific `HttpClientSettings` implementations, for `BasicHttpPoster.createDefaultHttpClientFactory()` and for the default of all message builders, because retries are handled on the phase4-level.
  The only exception is `Phase4PeppolCRLHttpClientSettings`, which keeps the automatic retries, because CRL downloads are not retried on the phase4-level.
  Until now Apache HttpClient additionally retried once for the HTTP status codes `429` and `503`, waiting for any `Retry-After` duration without a limit.
  This requires ph-web 11.5.0 or later (`HttpClientSettings.setDisableAutomaticRetries(boolean)`).
* Fixed the retry feasibility of failed SMP lookups (`Phase4SMPException.isRetryFeasible()` and therefore `EAS4UserMessageSendResult.TRANSPORT_ERROR` vs. `TRANSPORT_ERROR_NO_RETRY`) for the Peppol, BDXR and BDXR2 endpoint detail providers.
  Since peppol-commons 12.8.0 the classification was largely inverted: an unreachable SMP and HTTP 5xx responses were reported as "no retry", while HTTP 400 and 403 responses, an HTTP 404 response and a non-matching endpoint were reported as "retry feasible".
  The new class `SMPRetryClassifier` now decides: an unreachable SMP (unknown host, connection refused, timeout) can be retried, HTTP error responses are decided by their status code like the AS4 transmission, invalid SMP responses (e.g. invalid signature) and missing endpoints are not retried.
* The configuration property `phase4.http.response.accept.allstatuscodes` is planned to be removed in v5, so that all HTTP status codes are always accepted.

v4.8.4 - 2026-11-01
* The rejection of a pushed incoming UserMessage on leg 1 with an invalid RFC 2822 `eb:MessageId` with `EBMS:0009` that was added in v4.8.3 can now be **disabled**, because senders in production environments do not always adhere to the rules.
  Use the new configuration property `phase4.incoming.strict.messageids` (default `true`) for this, and `AS4Configuration.isIncomingStrictMessageIDs()` was added.
  If it is disabled, these messages only lead to a warning, like all other incoming cases.
  Whitespace-only values are included in this.
  The checks of outgoing `eb:MessageId` values are not affected and always apply.
  See [#413](https://github.com/phax/phase4/pull/413)
* An invalid `refToMessageID` set on a sender builder no longer makes `isEveryRequiredFieldSet()` fail, because the referenced ID may stem from a received message and is not under the control of the sender.
  The value is sent unchanged with a warning.
* An incoming message is now rejected with `EBMS:0102` if a decrypted attachment cannot be written to its temporary file.
  Before, this was only logged and the incomplete file was used.
  This also applied to a failed AEAD authentication tag check, which was only found at that point and ended with an HTTP 500 response.
* `IAS4IncomingMessageState.getDecryptingCertificateReferenceType()` now returns the reference type of the encrypted key.
  Before, it wrongly returned the one of the signature.
* (Peppol) As a consequence, the check that the decrypting certificate is provided as a BinarySecurityToken now really tests the encryption, as required by section 4.7 of the Peppol AS4 profile.
  So far it tested the signature instead.
  Messages using another key identifier type for the encryption are now rejected with `EBMS:0103`.
  Setting `phase4.peppol.inbound.reject-on-non-compliance` to `false` turns this into a logged error.
* (Peppol) An incoming message with more than one attachment is now rejected with `EBMS:0004`, before any attachment is read.
  Before, the additional attachments were read, ignored, and a Receipt was returned.
  The Peppol AS4 profile requires the SBDH in the first MIME attachment and the Peppol Business Message Envelope specification requires every payload to be wrapped in an SBDH, which leaves room for exactly one payload.
  Setting `phase4.peppol.inbound.reject-on-non-compliance` to `false` turns this into a logged error as well.
* (HR eDelivery, DBNAlliance) An incoming message with more than one attachment is now rejected with `EBMS:0004`, before any attachment is read.
  Before, the additional attachments were read, ignored, and a Receipt was returned.

v4.8.3 - 2026-10-28
* The transitive dependency `jasypt` is now excluded from `wss4j-ws-security-common`.
  It is only used by WSS4J's `JasyptPasswordEncryptor` for `ENC(...)` passwords in Merlin crypto properties, and that class is only created by WSS4J's `WSHandler`, which phase4 does not use.
  See [#410](https://github.com/phax/phase4/pull/410)
* Updated to ph-commons 12.5.3 - fixes the certificate revocation check: the configured `ERevocationCheckMode` and the soft fail setting were never applied, so the JDK default revocation checker was used and, in the default mode `CRL_BEFORE_OCSP`, the OCSP responder was contacted twice per check.
  The modes now behave as their names say and the revocation soft-fail toggle is now effective.
  If no CRL can be obtained via the `CRLCache`, the JDK now downloads the CRL from the distribution point itself, bypassing the configured `CRLDownloader`, and the `ocsp.enable` Security property no longer has any effect
* ebMS 3.0 Core section 5.2.2.1 requires `eb:MessageId` and `eb:RefToMessageId` to be a valid RFC 2822 `msg-id` (`id-left@id-right` without angle brackets).
  This is now checked.
  Incoming values are trimmed first (whitespace-only values are kept as they are).
  A pushed UserMessage on leg 1 with an invalid `eb:MessageId` - for example a whitespace-only value, a value without `@` or with embedded whitespace - is rejected with `EBMS:0009`.
  Invalid IDs in all other incoming cases (UserMessages on leg 2, pulled UserMessages, any `eb:RefToMessageId` and all SignalMessages) only lead to a warning, so that ongoing message exchanges are not disrupted.
  The profile validators also only emit warnings for this.
  Outgoing messages: an invalid `eb:MessageId` now fails (`IllegalArgumentException` in `MessageHelperMethods.createEbms3MessageInfo`), and an invalid `messageID` or `refToMessageID` set on a sender builder makes `isEveryRequiredFieldSet()` fail.
  A referenced ID that is passed to `createEbms3MessageInfo` - e.g. the ID of a received message - is sent unchanged with a warning.
  `MessageHelperMethods.setCustomMessageIDSuffix` now also rejects suffixes that would lead to invalid message IDs (e.g. a trailing dot or consecutive dots).
  Added `MessageHelperMethods.isValidMessageID`, `MessageHelperMethods.MESSAGE_ID_REGEX` and `AS4IncomingMessageState.getMessageMode()`.
  See [#412](https://github.com/phax/phase4/issues/412)

v4.8.2 - 2026-10-22
* Requires ph-commons 12.5.2
* (Peppol) Added the new configuration property `phase4.peppol.inbound.check-seat-id` (default `true`) to the `phase4-peppol-servlet`.
  If set to `false`, the Peppol seat ID pattern is no longer enforced for `PartyInfo/From/PartyId` and `PartyInfo/To/PartyId` of incoming messages, which is needed for Nemhandel Access Points.
  See [#408](https://github.com/phax/phase4/issues/408)
* Added the new submodule `phase4-profile-nemhandel` with the profile ID `nemhandel`.
  It reuses the Peppol PMode and validator, because the Nemhandel eDelivery specifications are based on the Peppol AS4 profile 2.0.2.
  The specifications are stored in the `docs` folder of the submodule.
  Nemhandel specific XAdES signatures, asynchronous responses and error codes are not yet supported.
  See [#408](https://github.com/phax/phase4/issues/408).
* An outgoing message that is answered with HTTP 401 (Unauthorized) now fails hard and is never retried, because phase4 cannot provide credentials on retry.
  The send result is `TRANSPORT_ERROR_NO_RETRY`.
  This applies independent of `phase4.http.response.accept.allstatuscodes`.
* A received SOAP Fault with the fault code `DataEncodingUnknown` now has the disposition `PERMANENT` (previously `TRANSIENT`), so it stops all HTTP retries.
* SOAP Fault detection of the outgoing client is now also applied to responses with a `multipart` Content-Type, and to Pull Request responses (the fault is logged and dumped, and not interpreted as an ebMS message).
  `AbstractAS4PullRequestBuilder` has a new optional `soapFaultConsumer` to receive the fault, and the `AS4BidirectionalClientHelper.sendAS4PullRequestAndReceive...` methods have new overloads with a trailing `IAS4SoapFaultConsumer` parameter.
  HTTP 405 and 415 responses are never treated as SOAP Faults, as required by SOAP 1.2 Part 2, Table 17.
* The AS4 servlet now uses the HTTP status code of the `Phase4IncomingException` (e.g. 500 for MustUnderstand) instead of always 400.
  Exceptions without a status code still result in 400.
* `AS4UnifiedResponse.setResponseError` only includes the stack trace in the HTTP response body if `GlobalDebug.isDebugMode()` is enabled; it is always logged.
* Added `AbstractAS4MessageBuilder.logHandler (ILogHandler)` to redirect the messages of `isEveryRequiredFieldSet ()` of all sender builders, e.g. to collect the names of the missing fields instead of only logging them as warnings.
  The default behaviour (log as warning) is unchanged

v4.8.1 - 2026-10-09
* Improved the Domibus compatibility mode (`phase4.compatibility.domibus`): `eb:MessageInfo/eb:Timestamp` is now always written with exactly 3 fraction digits.
  Previously this was only done if the milliseconds ended with a `0`, so timestamps with nanosecond precision (e.g. `.29147455Z`) were still rejected by Domibus.
  See [phoss-ap#106](https://github.com/phax/phoss-ap/issues/106)
* Added the new configuration item `phase4.incoming.duplicate.returnerror` (default `true`) to choose how incoming duplicate messages are handled: `true` returns the ebMS Error `EBMS:4001` (as before), `false` silently ignores the duplicate - the SPIs are not invoked and the usual Receipt is returned.
  See [discussion #406](https://github.com/phax/phase4/discussions/406).
  Also available as `AS4Configuration.isIncomingDuplicateReturnError()`
* Updated to peppol-commons 13.2.0

v4.8.0 - 2026-10-01
* Updated to WSS4J 4.0.2 - fixes [CVE-2026-85532](https://ws.apache.org/wss4j/advisories/CVE-2026-85532.txt), [CVE-2026-87830](https://ws.apache.org/wss4j/advisories/CVE-2026-87830.txt), [CVE-2026-88920](https://ws.apache.org/wss4j/advisories/CVE-2026-88920.txt), [CVE-2026-89238](https://github.com/advisories/GHSA-wm7f-562f-9g52), [CVE-2026-92121](https://ws.apache.org/wss4j/advisories/CVE-2026-92121.txt), [CVE-2026-92899](https://ws.apache.org/wss4j/advisories/CVE-2026-92899.txt) and [CVE-2026-95616](https://ws.apache.org/wss4j/advisories/CVE-2026-95616.txt)
* Added the new classes `AS4ConnectionDetails` and `AS4TlsConnectionDetails` that hold the details of the network connection a single AS4 message was transmitted over.
  `AS4ConnectionDetails` carries the HTTP version and the IP address and port of both ends, and - if TLS was used - an `AS4TlsConnectionDetails` with the protocol version, the cipher suite, the key size, the TLS session ID, the requested server names (SNI), the peer principal and certificate chain and the local principal and certificate chain.
  * For outgoing messages they are filled from the Apache HttpClient context and are available via `AS4ClientSentMessage.getConnectionDetails()` and the shortcut `getTlsConnectionDetails()`.
    Because the SSL session is provided for every request, this now also works for requests that reuse a pooled connection - previously only the peer certificates were captured, and only for a freshly established TLS connection
  * The resolved IP address is the one that was really contacted, which matters if DNS round robin, a CDN or a load balancer is in play.
    The peer principal is the cheap alternative to the full peer certificate chain, and the local principal and certificates are filled if TLS client authentication was used
  * For incoming messages the TLS details are filled from the TLS attributes of the Servlet request and are available via `IAS4IncomingMessageMetadata.getTlsConnectionDetails()`.
    The Servlet specification defines no attribute for the negotiated TLS protocol version, the SNI or the principals, so they stay empty - override the new method `AS4XServletHandler.createTlsConnectionDetails(HttpServletRequest)` to add container specific details
  * `IAS4IncomingMessageMetadata` additionally offers the new methods `getLocalAddr()`, `getLocalPort()`, `getServerName()`, `getHttpVersion()` and `getSecure()`, so that it is visible which local endpoint was addressed and whether the message arrived via TLS at all.
    Note: if TLS is terminated by a reverse proxy, all of this refers to the connection between the proxy and phase4
  * The JSON representation of the incoming message metadata (`AS4IncomingHelper.getIncomingMetadataAsJson`) contains the new elements `LocalAddr`, `LocalPort`, `ServerName`, `HttpVersion`, `Secure` and `TlsConnection`
  * The `Consumer` parameter of `BasicHttpPoster.sendGenericMessage(...)` and `BasicHttpPoster.sendGenericMessageWithRetries(...)` as well as the `AS4ClientSentMessage` constructors now take an `AS4ConnectionDetails` instead of a list of `X509Certificate`.
    `AS4ClientSentMessage.getRemoteTlsPeerCerts()` is kept as a shortcut.
    Backwards incompatible change
* (Peppol, HR eDelivery) The sending report now contains the details of the connection to C3 as `connection` (JSON) respectively `Connection` (XML).
  Unlike the raw HTTP response it is also emitted in case of success.
  The certificates are not part of it, because they are pretty large - use `getRawHttpResponse().getRemoteTlsPeerCerts()` to access them
* (Peppol) The Peppol inbound message handling now compares the AS4 `CollaborationInfo/Service`, `CollaborationInfo/Service/@type` and `CollaborationInfo/Action` against the Process Identifier and the Document Type Identifier of the SBDH, as mandated by section 4.6 of the Peppol AS4 profile.
  A mismatch currently only emits a warning - in one of the next versions it will be elevated to an error that rejects the message
* Fixed an error that the size of the encryption session key did not follow the configured encryption algorithm.
  By default a 128-bit key was used even if `aes256-cbc` or `aes256-gcm` was configured, so messages labelled as AES-256 were effectively encrypted with a 128-bit key.
  The default session key provider of `AS4CryptParams` is now derived from the encryption algorithm (an explicitly set provider still takes precedence, and `setSessionKeyProvider(null)` reverts to the derived one), and `AS4Encryptor` rejects a session key whose size does not match the algorithm.
  Added `ECryptoAlgorithmCrypt.getKeySizeBits()`, `ECryptoAlgorithmCrypt.createKeyGenerator()` and `AS4CryptParams.hasExplicitSessionKeyProvider()`.
  See [#401](https://github.com/phax/phase4/pull/401) - thx @Dinpo
* The PMode setting `ReceptionAwareness.DuplicateDetection` is now honoured for incoming messages.
  Previously it was stored but never consulted, so the duplicate check always ran.
  If the resolved PMode explicitly disables duplicate detection, the check is now skipped - the default behaviour is unchanged.
  See [#402](https://github.com/phax/phase4/pull/402) - thx @Dinpo
* (ENTSOG) Fixed the value of `ENTSOGPMode.ENTSOG_PARTY_ID_TYPE` to `http://www.entsoe.eu/eic-codes/eic-party-codes-x` (host `entsoe.eu`, not `entsog.eu`), as required by the ENTSOG AS4 Usage Profile.
  See [#403](https://github.com/phax/phase4/pull/403) - thx @Dinpo
* (ENTSOG) The default action of the ENTSOG PModes (`ENTSOGPMode` and `ENTSOG4PMode`) is now the AS4 default action `http://docs.oasis-open.org/ebxml-msg/as4/200902/action` instead of the ebMS test action, as required by section 2.3.1.2.2 of the ENTSOG AS4 Usage Profile.
  Added the constants `ACTION_DEFAULT` and `ACTION_TEST_SERVICE` to both classes.
  Added `createAgreementID(String, String, int)` to both classes, to create the AgreementRef value according to the recommended naming convention `http://entsog.eu/communication/agreements/<EIC_A>/<EIC_B>/<version>` of section 2.3.2
  See [#404](https://github.com/phax/phase4/issues/404) - thx @Dinpo
* Added the new configuration property `phase4.incoming.security.enforcepmode` (default: `false`; see `AS4Configuration.isIncomingSecurityEnforcePMode()`).
  If enabled, an incoming UserMessage must be signed if the effective PMode leg defines a signature algorithm, and it must be encrypted if the effective PMode leg defines an encryption algorithm.
  Otherwise it is rejected with `EBMS:0103` (Policy Noncompliance) before any message processor SPI is invoked.
  Signal messages are not affected.
  See [#404](https://github.com/phax/phase4/issues/404) - thx @Dinpo

v4.7.0 - 2026-09-23
* Updated to peppol-commons 13.0.0.
  It introduces the network neutral submodules `edelivery-commons`, `edelivery-id`, `edelivery-sbdh`, `smp-client-base` and `bdxr-id`, so that Peppol, DBNAlliance, HR eDelivery and future networks share their base types instead of each copying them.
  Several of the moved types are part of the phase4 API as well, so this version is **not** a drop-in replacement for v4.6.x.
  See [[Migrations]] for details
  * `ISMPTransportProfile` moved from `com.helger.peppol.smp` to `com.helger.edelivery.smp`.
    That changes the type of the constant `DEFAULT_TRANSPORT_PROFILE` as well as the signatures of `getTransportProfile()` and `setTransportProfile(ISMPTransportProfile)` in `AS4EndpointDetailProviderBDXR`, `AS4EndpointDetailProviderBDXR2`, `AS4EndpointDetailProviderPeppol` and `Phase4PeppolServletMessageProcessorSPI`.
    Backwards incompatible change
  * `ESMPTransportProfile.TRANSPORT_PROFILE_DBNA_AS4_V1` and `ESMPTransportProfile.TRANSPORT_PROFILE_ERACUN_AS4_V1` were removed - a network no longer needs to modify a Peppol enum to make its transport profiles known.
    `Phase4DBNAllianceServletMessageProcessorSPI.DEFAULT_TRANSPORT_PROFILE` is now of type `EDBNAllianceTransportProfile` and `Phase4HREDeliveryServletMessageProcessorSPI.DEFAULT_TRANSPORT_PROFILE` is now of type `EHREDeliveryTransportProfile`.
    Backwards incompatible change
  * The DNS based SMP URL providers moved from `com.helger.smpclient.url` to `com.helger.smpclient.url.dns`.
    `Phase4CEFSender.URL_PROVIDER`, `Phase4EDelivery2Sender.URL_PROVIDER` and `Phase4EudamedSender.URL_PROVIDER` keep their type `IBDXLURLProvider`, but it now refers to the new package.
    Backwards incompatible change
  * `Phase4PeppolSender.URL_PROVIDER` is now of type `com.helger.smpclient.url.dns.IBDXLURLProvider` instead of `com.helger.smpclient.url.IPeppolURLProvider`, because `IPeppolURLProvider` was deprecated in favour of `IBDXLURLProvider`.
    Backwards incompatible change
  * All classes of the submodule `dbnalliance-xhe` moved from the package `com.helger.peppol.xhe` to `com.helger.dbnalliance.xhe` - the class names are unchanged.
    The parameter type of `IPhase4DBNAllianceIncomingXHEHandlerSPI.handleIncomingXHE(...)` changed accordingly, so every implementation of that SPI needs to adapt its import.
    Backwards incompatible change
  * `PeppolSBDHDataReader.setCheckForCountryC1(boolean)` was removed - the Country C1 element of an incoming SBDH is now always checked, as soon as the SBDH value checks are enabled.
    The deprecated methods `Phase4PeppolDefaultReceiverConfiguration.setCheckSBDHForMandatoryCountryC1(boolean)` and `Phase4PeppolReceiverConfigurationBuilder.checkSBDHForMandatoryCountryC1(boolean)` therefore no longer have any effect.
    Behavioural change
  * `MozillaNSSTrustStore` moved from `com.helger.peppol.security` to `com.helger.nss` in the new standalone project [ph-nss](https://github.com/phax/ph-nss), because the Mozilla NSS root certificates have nothing to do with Peppol and are updated every couple of weeks.
    `phase4-profile-peppol` therefore declares the new dependency `com.helger:ph-nss` for `Phase4PeppolHttpClientSettings.setSSLContextPeppolMozillaNSS()`.
    The API of the class is unchanged
  * The NAPTR lookup of `AbstractBDXLURLProvider.getSMPURIOfParticipant` now uses an absolute DNS name, so that the DNS search path of the operating system is no longer applied to it.
    Previously an unresolvable participant lead to one additional DNS query per `search` entry of the operating system resolver configuration, each of which could run into the full DNS timeout
* Updated to peppol-reporting 4.4.0
* Updated to peppol-ap-support 2.4.0
* The WAR modules `phase4-test`, `phase4-server-webapp`, `phase4-peppol-server-webapp` and `phase4-dbnalliance-server-webapp` are no longer published to Maven Central.
  Each WAR contains all its runtime dependencies, so together they made up roughly 95 of the 108 MB of the v4.7.0 release bundle.
  The WARs are still part of the build and can be created locally via `mvn clean install`

v4.6.2 - 2026-09-23
* Updated to ph-commons 12.4.0.
  `ph-security` no longer requires Bouncy Castle at runtime - its `ph-bc` dependency was changed from `optional` to `test` scope.
  Together with the `peppol-commons` and the `cryptacular` entries below, no dependency of a default phase4 setup - including `phase4-peppol-client` - declares Bouncy Castle anymore.
  Note the incompatible change in the certificate revocation check: `CRLHelper.getAllDistributionPoints(X509Certificate)` now rejects a "CRL Distribution Points" certificate extension that is not valid DER, whereas Bouncy Castle additionally accepted a few BER encodings.
  Such a decoding failure is now handled like a failed CRL download, so the revocation status of a certificate with such an extension is "unknown" instead of leading to an exception
* Updated to ph-web 11.4.5 - the system default trust store (JRE `cacerts` or `javax.net.ssl.trustStore`) is now cached in memory, instead of being loaded for each created HTTP client with revocation checking enabled
* Updated to peppol-commons 12.10.0.
  The module `peppol-commons` no longer depends on `ph-bc`, so a Peppol setup of phase4 does not pull in Bouncy Castle transitively anymore either.
  If you need to read `BCFKS` trust stores, you have to add `ph-bc` (or Bouncy Castle) to your project explicitly.
  Additionally the Peppol MLS 1.0.1 Schematron is now shipped as a precompiled XSLT, which speeds up the first MLS validation significantly.
  Note that `IdentifierValidator`, `IParticipantIdentifierValidatorSPI` and `PeppolParticipantIdentifier.isSemanticallyValid()` were moved to the new module `peppol-id-checks` in peppol-commons 12.9.0 - phase4 itself does not use them, but applications that do need to add that module explicitly
* Updated to peppol-reporting 4.3.0 - the EUSR and TSR Schematron validation now uses precompiled XSLTs instead of compiling the Schematron at runtime, and `TSRReportingItemAccumulator` now also ignores document types that are not eligible for TSR (backwards incompatible change)
* An incoming User Message that contains fewer ebMS `PartInfo` elements than it has payloads is now rejected with `EBMS:0003` (Value Inconsistent), instead of failing with an `IndexOutOfBoundsException`.
  The attachment consistency check of `SoapHeaderElementProcessorWSS4J` matches the `Content-ID` header of the *n*th MIME attachment against the `href` of the *n*th `PartInfo` element - offset by one, if a SOAP `Body` payload is present - and that lookup was performed without checking the number of contained `PartInfo` elements first.
  See [#399](https://github.com/phax/phase4/issues/399)
* A received SOAP Fault can now be read back from its JSON serialization.
  * Added the new static method `AS4SoapFault.createFromJsonOrNull(IJsonObject)` that creates an `AS4SoapFault` from a JSON object created by `AS4SoapFault.getAsJsonObject()`.
    The contained "disposition" is not read back, because it is solely derived from the fault code, and the namespace prefixes of the fault code and the fault subcode are not restored, because they are not part of the used Clark notation
  * `AS4SoapFault.getAsJsonObject()` now also contains the raw XML of the fault response in the new property `rawXML`, so that the JSON serialization is lossless.
    That property is therefore also part of the JSON sending report of `Phase4PeppolSendingReport`, `Phase4DBNAllianceSendingReport` and `Phase4HREdeliverySendingReport` now.
    `AS4SoapFault.getAsMicroElement(String,String)` is unchanged and still contains no raw XML
  * The used JSON property names are now available as the public constants `AS4SoapFault.JSON_SOAP_VERSION`, `JSON_FAULT_CODE`, `JSON_FAULT_SUBCODE`, `JSON_FAULT_REASON`, `JSON_FAULT_ACTOR_ROLE`, `JSON_FAULT_DETAIL`, `JSON_RAW_XML` and `JSON_DISPOSITION`
* The Peppol profile now requires the SOAP `Body` of an incoming message to be empty as well.
  The Peppol AS4 profile allows only one payload and it must be transported as a MIME attachment - it may not be put into the SOAP `Body`.
  * `PeppolCompatibilityValidator` implements the new method `IAS4ProfileValidator.validateSoapMessage(Document,ESoapVersion,ErrorList)` and reports an error, if the SOAP `Body` is missing, or if it contains a child element or non-whitespace text
* The BDEW profile now requires the SOAP `Body` of an incoming message to be empty, and it no longer requires the SOAP `Body` element to be covered by the signature.
  The BDEW AS4 profile v1.1 mandates an empty SOAP `Body` - payload is always transferred as a MIME attachment.
  Additionally the signature of the SOAP `Body` is only a recommendation ("sollte", not "muss") according to the technical BDEW AS4 FAQ, so that "Path Switch" requests must be accepted both as "SOAP with Attachments" and as "Simple SOAP".
  See [#396](https://github.com/phax/phase4/pull/396) - thx @beth-soptim
  * Added the new method `IAS4ProfileValidator.validateSoapMessage(Document,ESoapVersion,ErrorList)` that allows an AS4 profile to validate the SOAP document as such.
    It has an empty default implementation, so existing implementations of `IAS4ProfileValidator` need no change.
    `AS4IncomingHandler` calls it for incoming User Messages, between `validatePMode` and `validateUserMessage`
  * `BDEWCompatibilityValidator` implements the new method and reports an error, if the SOAP `Body` is missing, or if it contains a child element or non-whitespace text
  * `BDEWCompatibilityValidator` now also overrides `getRequiredSignedParts(boolean)` and requires only `EBMS_MESSAGING` and `ATTACHMENTS` to be signed - independent of whether the message has attachments or not
* The transitive dependency `cryptacular` is now excluded from `wss4j-ws-security-dom`.
  It is only used by the OpenSAML integration of WSS4J, which phase4 does not use, but it was the last transitive dependency that pulled Bouncy Castle (`bcprov-jdk18on` and `bcpkix-jdk18on`) into every AS4 application.
  Together with the `optional` declaration of `ph-bc` in v4.6.1, a default phase4 setup now has no Bouncy Castle on the runtime classpath at all - signing and encryption continue to run through WSS4J/JCA.
  See [#395](https://github.com/phax/phase4/pull/395) - thx @gregjotau
  * Added the new test `AS4SignatureWithoutBCTest` in `phase4-test` that runs a complete AS4 sign and verify cycle in an isolated class loader, from which the packages `org.bouncycastle`, `com.helger.bc` and `org.cryptacular` are hidden

v4.6.1 - 2026-08-24
* A PMode template that is synthesized for an incoming message now carries the `Service` and the `Action` of that message.
  Previously `AS4DefaultPModeResolver` received both values, used them to look up an existing PMode, and silently dropped them when it had to fall back to the AS4 profile template.
  As a result, a profile validator that checks `PMode.Leg[x].BusinessInfo.Service` or `...Action` could never succeed on such a template - which made every incoming message fail for receivers that do not pre-register their PModes.
  Of the shipped profiles, only BDEW performs those checks.
  See [#213](https://github.com/phax/phase4/issues/213) - thx @ErrorCode-404 and @haniatadapton
  * Added the new method `IAS4Profile.createPModeTemplate(String,String,String,String,String)` that additionally takes the Service and the Action.
    It has a default implementation that delegates to the existing 3 argument method and afterwards fills in the Service and the Action of leg 1, but only if the created template left them empty - so existing implementations of `IAS4Profile` need no change
  * Added the new method `AS4DefaultPModeResolver.createDefaultPMode(String,String,String,String,String)`, which is now used by `findPMode`.
    The 3 argument version was deprecated and is no longer called
* Which message parts must be covered by the signature of an incoming message is now AS4 profile specific, instead of being hard wired in `AS4IncomingHandler`.
  The generic default no longer requires the SOAP `Body` element to be signed, if the incoming message contains attachments: the AS4 profile chapter 5.1.4 requires the (possibly empty) SOAP `Body` to be part of the signature, but chapter 5.1.5 requires only the `eb:Messaging` header element and all MIME body parts for "SOAP with Attachments" messages - so the previous check was too strict for those.
  The ebMS `Messaging` header element and all attachments are still required to be covered in all cases.
  See [#392](https://github.com/phax/phase4/issues/392)
  * Added the new enum `IAS4ProfileValidator.ESignedPart` with the values `EBMS_MESSAGING`, `SOAP_BODY` and `ATTACHMENTS`
  * Added the new method `IAS4ProfileValidator.getRequiredSignedParts(boolean)` that returns the parts to be covered, based on whether the message has attachments or not.
    Profiles with different requirements can override it
  * Added the new static method `IAS4ProfileValidator.getDefaultRequiredSignedParts(boolean)` with the generic AS4 rules.
    It is used by the default implementation of `getRequiredSignedParts`, as well as for messages without an AS4 profile, and can be called by overriding implementations
  * The AS4 profile is now determined before the signature coverage check instead of after it.
    None of the shipped profiles overrides the generic rules
* The dependency to `ph-bc` (Bouncy Castle) is now `optional` in `phase4-lib`, so that it is no longer inherited by every consumer.
  Only the deprecated Bouncy Castle based OID API - as well as reflection and AOT tooling that eagerly resolves all method descriptors - still requires it at runtime.
  Actual signing and encryption is unaffected and continues to run through WSS4J/JCA.
  See [#389](https://github.com/phax/phase4/pull/389) - thx @gregjotau
  * Added the new method `ICryptoAlgorithmCrypt.getOIDString()` that returns the OID of the algorithm in dot-decimal notation, without referencing a Bouncy Castle type.
    It has a default implementation that delegates to `getOID()`, so existing implementations keep working
  * The seven `ECryptoAlgorithmCrypt` values now hold their OID as a `String` constant instead of initializing it from `CMSAlgorithm`.
    The resolved OIDs are unchanged
  * Deprecated `ICryptoAlgorithmCrypt.getOID()` in favour of `getOIDString()`.
    `ECryptoAlgorithmCrypt.getOID()` now creates the `ASN1ObjectIdentifier` lazily and interns it, so that identity comparisons against the Bouncy Castle constants (e.g. `CMSAlgorithm.AES128_GCM`) keep working as before
  * `ph-bc` is now explicitly declared in `phase4-profile-bdew`, which directly uses Bouncy Castle APIs, and in the tests of `phase4-bdew-client` and `phase4-edelivery2-client`

v4.6.0 - 2026-08-12
* Updated to peppol-commons 12.8.0.
  Relevant for Peppol dynamic discovery: `SMPClientReadOnly.getServiceGroupOrNull` and `getServiceMetadataOrNull` (as well as the `BDXR2ClientReadOnly` counterparts) now throw the new exception `SMPClientSMPUnavailableException`, if the SMP could not be contacted at all, instead of returning `null`.
  Previously an SMP outage was indistinguishable from an HTTP 404 answer, so a temporary infrastructure problem looked like "the receiver does not support this document type".
  `SMPClientSMPUnavailableException` derives from the deprecated `SMPClientParticipantNotFoundException`, so existing `catch` blocks keep working.
  Additionally `CachingSMPClientReadOnly` now uses the new shareable `SMPClientCache`, so its methods `setCacheTTL` / `getCacheTTL` and the constant `DEFAULT_CACHE_TTL` were removed
* Updated to ph-web 11.4.3 - incoming requests are now wrapped in a `SafeHttpServletRequest`, which avoids "The request object has been recycled" errors, e.g. from the long running request monitor
* Updated to commons-codec 1.22.1
* The dependency to `phive-rules-en16931` is now explicitly declared in `phase4-peppol-client`, because `Phase4PeppolValidation` requires it but it was only present transitively.
  See [#388](https://github.com/phax/phase4/pull/388) - thx @gregjotau
* The unused transitive dependency `ph-tenancy-accarea` - a new submodule of ph-masterdata 8.2.0 - is now excluded from `ph-oton-security` in `phase4-lib`.
  See [#390](https://github.com/phax/phase4/issues/390)
* The signature of an incoming message is now checked for its actual coverage.
  So far it was sufficient that *any* element was correctly signed for a message to count as "signed" - it was never checked that the signature really covers the relevant message parts.
  This is the base of XML signature wrapping attacks.
  Now the ebMS `Messaging` header element, the SOAP `Body` element and all attachments must be covered by the signature, otherwise the message is rejected with `EBMS:0103` (Policy Noncompliance).
  The comparison of the signed elements is based on object identity, so that a semantically equal but different element - as it is used in wrapping attacks - is not accepted.
  See [#318](https://github.com/phax/phase4/issues/318) - thx @gbdevw
  * Added the new methods `IAS4IncomingMessageState.getAllSignedElements()`, `getAllSignedAttachmentIDs()`, `isElementSigned(Element)` and `isAttachmentSigned(String)` as well as the new method `AS4IncomingMessageState.setSignatureCoverage(...)`
  * The new configuration property `phase4.incoming.signature.requirefullcoverage` (default: `true`; see `AS4Configuration.isIncomingSignatureRequireFullCoverage()`) allows to fall back to the previous behaviour, in which an incomplete signature coverage is only logged as a warning
  * Behavioural change: incoming messages of non-conformant peers, that do not sign all of the mentioned parts, are now rejected by default
* Incoming attachments are now protected against "decompression bombs" - a small compressed attachment that expands to an arbitrary large amount of data.
  Because the decompression happens lazily while the payload is read, exceeding one of the limits surfaces as an `IOException` (of the new type `AS4SizeLimitException`) on the attachment stream.
  The message processors of the Peppol, DBNAlliance and HR eDelivery profiles translate this into the AS4 error `EBMS:0303` (Decompression Failure); custom `IAS4IncomingMessageProcessorSPI` implementations should do the same.
  See [#318](https://github.com/phax/phase4/issues/318) - thx @gbdevw
  * Added the new configuration property `phase4.incoming.attachment.maxdecompressedsize.bytes` (default: 1 GB; see `AS4Configuration.getIncomingAttachmentMaxDecompressedSizeBytes()`) that limits the total decompressed size of a single attachment
  * Added the new configuration property `phase4.incoming.attachment.maxcompressionratio` (default: `1000`; see `AS4Configuration.getIncomingAttachmentMaxCompressionRatio()`) that limits the ratio of decompressed to compressed bytes.
    The first 1 MB of decompressed content is always accepted, to avoid false positives caused by the read ahead buffering of the decompressing stream
  * Added the new class `AS4DecompressLimitInputStream` that implements both checks in a streaming way
* Incoming messages are now limited in their overall size, in the number of attachments and in the size of a single attachment.
  Exceeding one of the limits is answered with HTTP status code 400 (Bad Request, not retryable).
  See [#318](https://github.com/phax/phase4/issues/318) - thx @gbdevw
  * Added the new configuration property `phase4.incoming.maxmessagesize.bytes` (default: 1 GB; see `AS4Configuration.getIncomingMaxMessageSizeBytes()`)
  * Added the new configuration property `phase4.incoming.maxattachmentcount` (default: `100`; see `AS4Configuration.getIncomingMaxAttachmentCount()`)
  * Added the new configuration property `phase4.incoming.attachment.maxsize.bytes` (default: 1 GB; see `AS4Configuration.getIncomingAttachmentMaxSizeBytes()`)
  * All three properties use a value &lt; 0 to disable the respective check
  * Added the new class `AS4SizeLimitedInputStream` that counts the read bytes and optionally enforces a maximum, as well as the new exception class `AS4SizeLimitException`
* Incoming multipart messages are now parsed in a streaming way, so that a received MIME part is no longer fully loaded into memory before the 64 KB "keep in memory" check is performed.
  Peak heap usage per received MIME part is now constant instead of proportional to the part size, and the previous ~2 GB per-part limit (Java array size) no longer applies.
  See [#382](https://github.com/phax/phase4/issues/382) - thx @shunkica
  * Added the new class `AS4IncomingMimePart` that represents a single streamed MIME part - only the header section is parsed eagerly, the content stays on the stream
  * The header section of a single incoming MIME part is now limited in size, so that malformed or malicious parts can no longer consume unbounded heap memory via huge header sections.
    The limit can be changed via the new configuration property `phase4.incoming.mime.maxpartheadersize.bytes` (default: 65536 = 64 KB; see `AS4Configuration.getIncomingMimeMaxPartHeaderSizeBytes()`).
    Configured values below the minimum of 1024 bytes (see `AS4Configuration.MIN_PHASE4_INCOMING_MIME_MAX_PART_HEADER_SIZE_BYTES`) are ignored with a warning, and the default value is used instead
  * The method `IAS4IncomingAttachmentFactory.createAttachment` now takes an `AS4IncomingMimePart` instead of a `MimeBodyPart` parameter - custom implementations of this interface must be adapted.
    Backwards incompatible change
  * Added the new overload `WSS4JAttachment.createIncomingFileAttachment(AS4IncomingMimePart, AS4ResourceHelper)` that spills the streamed content to a temporary file if it exceeds the in-memory threshold
  * Deprecated `WSS4JAttachment.createIncomingFileAttachment(MimeBodyPart, AS4ResourceHelper)` as it requires the fully loaded MIME part.
    Marked as `forRemoval = true, since = "4.6.0"`
  * Added the new constant `WSS4JAttachment.MAX_IN_MEMORY_BYTES` that exposes the existing 64 KB in-memory threshold for incoming attachments
  * Attachments kept in memory now retain only an array of the exact content size instead of the full 64 KB read buffer
  * Malformed MIME parts (header section exceeding the configured maximum size, unknown `Content-Transfer-Encoding`) are now rejected with HTTP status code 400 (Bad Request, not retryable) instead of HTTP 500
* Signed attachments that are backed by a temporary file are no longer pulled onto the heap while their signature digest is calculated.
  WSS4J digests every signed attachment via `mark()` / read-to-end / `reset()`, and the heap buffering streams used so far honoured that mark by keeping the whole attachment in memory - a 250 MB attachment peaked at ~390 MB of heap, defeating the temporary file spill exactly on the digest path.
  Peak heap usage is now constant, and the previous ~2 GB limit of heap buffering `mark()` / `reset()` no longer applies to file backed attachments.
  Sending and receiving are affected alike.
  See [#380](https://github.com/phax/phase4/issues/380) - thx @shunkica
  * Added the new class `MarkableFileInputStream` that implements `mark()` / `reset()` by re-positioning the underlying `RandomAccessFile` instead of buffering the read bytes on the heap.
    It is now used for all file backed attachment source streams
  * Known limitation: incoming attachments that are encrypted *and* signed are not covered yet, because WSS4J digests its own `CipherInputStream`, which does not support `mark()` / `reset()`
  * Known limitation: verifying a signed attachment still costs one heap copy per signed reference, because WSS4J unconditionally enables the `javax.xml.crypto.dsig.cacheReference` property (see [WSS-727](https://issues.apache.org/jira/browse/WSS-727)).
    Sending is not affected by this
* Non-parseable bodies of non-success HTTP responses (status code &ge; 300) are now logged at `WARN` instead of `ERROR` level, as they typically represent infrastructure error pages (e.g. HTML from a load balancer or reverse proxy) rather than AS4 protocol violations.
  Genuine inbound requests and signed error messages returned with a 2xx status code keep logging at `ERROR`.
  See [#378](https://github.com/phax/phase4/issues/378) - thx @AnthonyL1996
* `BasicHttpPoster` can now reuse HTTP connections across requests via an optional shared `HttpClientManager`.
  The new methods `getSharedHttpClientManager()` / `setSharedHttpClientManager(HttpClientManager)` let the caller supply a manager that is reused for all requests instead of creating and closing a new one per request.
  The caller owns and must close the shared manager; when it is set, the configured `HttpClientFactory` is ignored.
  See [#379](https://github.com/phax/phase4/pull/379) - thx @gregjotau
* Plain SOAP Fault responses are now explicitly detected, classified and surfaced on the client side.
  Per ebMS 3.0 Core, ebMS layer faults should be expressed as `eb:Error` signals, but a peer may still respond with a plain SOAP Fault (1.1 or 1.2) - previously such responses were misreported as "no Signal Message received" or pointlessly retried.
  See [[SOAP Handling]] for further details
  * Added the new class `AS4SoapFault` that detects and represents a received SOAP Fault.
    Detection accepts both the SOAP 1.1 and the SOAP 1.2 namespace, independent of the SOAP version of the conversation, and works independent of the HTTP response status code (non-conforming peers may return faults with HTTP 200)
  * Added the new enum `EAS4FaultDisposition` (`PERMANENT`/`TRANSIENT`).
    `AS4SoapFault.getDisposition()` maps the fault codes `Client`/`Sender`, `VersionMismatch` and `MustUnderstand` to `PERMANENT`; `Server`/`Receiver` as well as unknown or absent fault codes map to `TRANSIENT`
  * Added the new enum `EAS4ResponseType` (`RECEIPT`, `EBMS_ERROR`, `SOAP_FAULT`, `EMPTY`, `UNPARSABLE`).
    The synchronous response to an outgoing AS4 UserMessage is now classified into this enum and logged accordingly
  * Added the new callback interface `IAS4SoapFaultConsumer` that can be registered on the user message builders via the new method `AbstractAS4UserMessageBuilder.soapFaultConsumer(...)`.
    If no consumer is registered, a received SOAP Fault is logged on error level (see the new default implementation `LoggingAS4SoapFaultConsumer`).
    The raw fault XML is routed through the existing `IAS4IncomingDumper`
  * Added the new overload `AS4BidirectionalClientHelper.sendAS4UserMessageAndReceiveAS4SignalMessage(...)` that additionally takes an `IAS4SoapFaultConsumer` as the last parameter.
    The previous overload without it was deprecated and marked as `forRemoval = true, since = "4.6.0"`
  * Added the new constant `EAS4UserMessageSendResult.SOAP_FAULT_RECEIVED` that is returned by `sendMessageAndCheckForReceipt()` if a SOAP Fault was received as the response
  * Added the new exception class `AS4SoapFaultException` that is thrown if a received SOAP Fault has a `PERMANENT` disposition and the HTTP retries were stopped
  * Added the new methods `AS4SoapFault.getAsJsonObject()` and `AS4SoapFault.getAsMicroElement(String, String)` for standardized JSON and XML serialization of a received SOAP Fault
  * Added the new methods `getAS4SoapFault()`, `hasAS4SoapFault()` and `setAS4SoapFault(AS4SoapFault)` to `Phase4PeppolSendingReport`, `Phase4DBNAllianceSendingReport` and `Phase4HREdeliverySendingReport` - a received SOAP Fault is now part of the JSON and XML sending report serialization (element `as4SoapFault` resp. `AS4SoapFault`)
  * Behavioural change: if `phase4.http.response.accept.allstatuscodes` is disabled, a SOAP Fault with a `PERMANENT` disposition now stops all remaining HTTP retries immediately - previously all configured retries were exhausted
* A pre-build Peppol SBDH can now be sent out unaltered, without the previous "parse and recreate" round trip.
  `Phase4PeppolSender.PeppolUserMessageSBDHBuilder.payloadAndMetadata(PeppolSBDHData)` recreates the SBDH from the provided data, so it costs an additional marshalling step and silently drops everything that is not covered by `PeppolSBDHData`.
  See [#61](https://github.com/phax/phase4/issues/61) - thx @kukel
  * Added the new method `Phase4PeppolSender.PeppolUserMessageSBDHBuilder.payloadAndMetadata(byte[])` that extracts the sender participant ID, the receiver participant ID, the document type ID, the process ID and the country C1 from the provided SBDH bytes, but sends out the original bytes unaltered
  * Added the new method `Phase4PeppolSender.PeppolUserMessageSBDHBuilder.payloadAndMetadata(byte[], PeppolSBDHDataReader)` that additionally allows to customize the reader used for the metadata extraction (e.g. to disable the value checks)
  * Added the new method `Phase4PeppolSender.PeppolUserMessageSBDHBuilder.payloadBytes()` to retrieve the currently set SBDH payload bytes

v4.5.4 - 2026-07-20
* Updated to BouncyCastle 1.85 fixing myriads of CVEs
* Binds to phive 12.1.0 and ph-schematron 10.0.0
* The original compressed attachment data is now preserved, so that it can be stored for non-repudiation purposes.
  This is necessary, because the digital signature digests are calculated over the compressed data, and e.g. GZIP compression is not deterministic, so the compressed data cannot be re-created from the decompressed data.
  See [#361](https://github.com/phax/phase4/issues/361) - thx @shunkica
  * New method `IAS4Attachment.getCompressedSourceStreamProvider()` provides the attachment data in the compressed form - for incoming messages the data as received (after eventual decryption), for outgoing messages the data as transmitted (before eventual encryption).
    It returns `null` for non-compressed attachments.
  * For incoming messages, the SPI handlers can use it on the received attachments, e.g. to store the compressed data as non-repudiation evidence together with the signed receipt
  * For outgoing messages, the new callback method `IAS4ClientBuildMessageCallback.onBuiltAttachments(...)` provides access to all attachments (including the compressed data) after compression, but before signing and encryption took place
  * Incoming compressed attachments of encrypted messages can now be read multiple times (previously they could only be read once)

v4.5.3 - 2026-07-05
* Updated to ph-commons 12.3.2 - security improvements and cache multi-threading bug fixes

v4.5.2 - 2026-07-02
* Updated to peppol-commons 12.5.1
* (DBNAlliance) Using the new `DBNAllianceIdentifierFactory` for all senders and receivers by default.
  It ensures that document type and process identifiers are handled case-insensitive.
* (Peppol) Extended the Peppol sender builder with the method `performSeatIDCheck` to disable the check for Nemhandel.
  See [#376](https://github.com/phax/phase4/issues/376) - thx @MirzaSaadatBaig-NTTDATA
* (Peppol) Extended `Phase4PeppolSender.createSBDH` to include MLS_TYPE and MLS_TO parameters.
  See [#377](https://github.com/phax/phase4/issues/377)

v4.5.1 - 2026-05-22
* (Peppol) Improved backwards compatibility around the 4.5.0 AP TLS truststore default change.
  See [#372](https://github.com/phax/phase4/issues/372) - thx @Loulouw
  * `Phase4PeppolHttpClientSettings` got a new method `setSSLContextPeppolMozillaNSS()` that installs an `SSLContext` using the Mozilla NSS root certificate trust store from `peppol-commons` (`MozillaNSSTrustStore.TRUSTSTORE`) - the strictest production option for Peppol TLS, matching the trust store used by Mozilla products
  * The pre-4.5.0 "trust everything" behaviour can still be restored explicitly via the inherited `HttpClientSettings.setSSLContextTrustAll()` - the class-level Javadoc and a one-shot INFO log on construction now point users at both options
  * TLS handshake and PKIX certification path failures during message sending are now detected in `AbstractAS4UserMessageBuilderMIMEPayload` and wrapped in a `Phase4Exception` whose message points at the Migrations wiki page and the helper methods, instead of the previous generic `"Wrapped Phase4Exception"`
  * Wiki: `Profile-Peppol.md` gained a defaults-at-a-glance table for `Phase4PeppolHttpClientSettings`; `Development.md` gained contributor guidelines for soft-deprecating connectivity-default changes and a release-notes convention for `HttpClientSettings` changes; `Migrations.md` now lists the three explicit truststore options for the 4.4.x &rarr; 4.5.x upgrade
* The remote TLS server certificate chain of an outbound HTTPS request is now captured and propagated to the response `IAS4IncomingMessageMetadata`, so consumers can validate the response signal against the TLS peer (e.g. the BDEW use case of validating the AS4 NRR signature against the TLS server certificate).
  See [#368](https://github.com/phax/phase4/issues/368) - thx @koes-soptim
  * `IAS4IncomingMessageMetadata` was extended to distinguish remote TLS *client* certs (presented by an inbound peer) from remote TLS *peer* certs (presented by an outbound server)
    * New methods `remoteTlsClientCerts()` / `hasRemoteTlsClientCerts()` and `remoteTlsPeerCerts()` / `hasRemoteTlsPeerCerts()`
    * Existing `remoteTlsCerts()` / `hasRemoteTlsCerts()` and `setRemoteTlsCerts(X509Certificate[])` are deprecated for removal and now delegate to the `*ClientCerts` variants (no behavioural change)
    * New setter `setRemoteTlsPeerCerts(ICommonsList<X509Certificate>)` on `AS4IncomingMessageMetadata`
  * `BasicHttpPoster` and `IHttpPoster` got new overloads of `sendGenericMessage(...)` and `sendGenericMessageWithRetries(...)` that take an optional `Consumer<? super ICommonsList<X509Certificate>>` to surface the captured peer certificates.
    The previous overloads are deprecated for removal but keep working
  * `AS4ClientSentMessage` got a new constructor parameter `aRemoteTlsPeerCerts` and a getter `getRemoteTlsPeerCerts()`.
    The previous 4-argument constructor is deprecated for removal
  * `AS4BidirectionalClientHelper` automatically propagates the captured peer certificates onto the response metadata in all three `sendAS4...AndReceive...` methods
* The usage of proxy configuration parameters, no longer needs the `http.proxy.enabled=true` configuration property to be present.
  This was an unfortunate regression in v4.5.0.
  See [#373](https://github.com/phax/phase4/issues/373) - thx @canardoFR

v4.5.0 - 2026-05-01
* Updated to ph-commons 12.2.5
* Updated to ph-web 11.4.0
* Updated to peppol-commons 12.5.0
* `AS4Configuration` configuration item `phase4.incoming.duplicatedisposal.minutes` is now also supported as `phase4.incoming.duplicatedisposal` using the new unit-less duration format introduced in ph-commons 12.2.5 (e.g. `10m` or `1h 30m`).
  The legacy `.minutes` key keeps working but logs a deprecation warning.
  * New method `AS4Configuration.getIncomingDuplicateDisposal()` returning a `Duration`
  * Existing method `AS4Configuration.getIncomingDuplicateDisposalMinutes()` is deprecated and now delegates to the Duration-based getter
* HTTP client timeout, retry interval and other duration-style configuration values consumed via `HttpClientSettingsConfig` (from ph-web 11.4.0) now accept the new unit-less form (`http.timeout.connect=5s`, `http.timeout.response=2m`, `http.retry.interval=10s`, ...).
  The legacy `.millis`/`.seconds`/`.minutes`/`.hours` per-unit-suffix keys keep working but log a deprecation warning.
* Made 4-argument `AS4DuplicateItem` constructor public
* Added new EBMS error code `EBMS:4001` which is phase4 specific and refers to receiving a duplicate AS4 message
* (Peppol) The CRL downloader for Peppol is now limited to downloading CRLs from `http://crl.one.nl.digicert.com/` and below
* (Peppol) Support for G2 certificates was removed - both from the trusted CAs in the code as well as from the predefined truststores
* (Peppol) Added new class `Phase4PeppolCRLHttpClientSettings` for the default CRL settings - has shorter timeouts than the default ones
* (Peppol) SMP signing certificates are now checked for revocation by default
* (Peppol) Extended `Phase4PeppolReceiverConfiguration` and `Phase4PeppolDefaultReceiverConfiguration` with new options to control the revocation check of SMP response certificates
  * New builder methods `smpRevocationCheckMode(ERevocationCheckMode)` and `smpRevocationSoftFail(boolean)`
  * Matching static getters/setters on `Phase4PeppolDefaultReceiverConfiguration`
  * Both values are applied to SMP clients created internally via `getOrCreateSMPClientForRecipient(IParticipantIdentifier)`.
    Pre-built SMP clients passed via `serviceMetadataProvider(...)` must be configured by the caller.
* (Peppol) Extended `Phase4PeppolSender` builder with new options to control the revocation check of the receiver AP certificate on a per-send basis
  * New builder methods `apRevocationCheckMode(ERevocationCheckMode)` and `apCacheRevocationCheckResult(ETriState)`
  * Defaults preserve the previous behaviour (use the JVM-wide defaults from `CertificateRevocationCheckerDefaults`)
* (Peppol) Added a revocation soft-fail toggle for the AP certificate check, surfacing the new `ECertificateCheckResult.REVOCATION_STATUS_UNKNOWN` value from ph-commons 12.2.4
  * `Phase4PeppolSender` builder method `apRevocationSoftFail(boolean)` for the outbound receiver AP certificate check
  * `Phase4PeppolReceiverConfiguration` builder method `apRevocationSoftFail(boolean)` and `Phase4PeppolDefaultReceiverConfiguration.setAPRevocationSoftFail(boolean)` for the inbound signing certificate check
  * When enabled, only `REVOCATION_STATUS_UNKNOWN` (e.g. unreachable CRL with no working OCSP fallback) is logged at WARN and accepted; all other invalid states still hard-fail
  * Default is `false` (strict) to preserve the previous behaviour
* (Peppol) AP and SMP connections can now be done with TLS 1.3 and TLS 1.2 by default

v4.4.3 - 2026-04-19
* Updated to BouncyCastle 1.84 (fixing CVE-2026-5588, CVE-2025-14813 and CVE-2026-5598)
* Extended `AS4IncomingHelper.getIncomingMetadataAsJson` to include all fields from `IAS4IncomingMessageMetadata`: `RemoteTlsCerts`, `RequestMessageID` and `ResponseHttpStatusCode`

v4.4.2 - 2026-03-28
* (Peppol) Extended `Phase4PeppolReceiverConfiguration` to support dynamic per-participant SMP resolution via `ISMLInfo` + `ISMPURLProvider` as an alternative to a fixed `ISMPExtendedServiceMetadataProvider`
  * New builder methods `smlInfo(ISMLInfo)` and `smpURLProvider(ISMPURLProvider)`
  * New method `getOrCreateSMPClientForRecipient(IParticipantIdentifier)` to dynamically create an SMP client per recipient
* (Peppol) Extended `Phase4PeppolDefaultReceiverConfiguration` with static `setSMLInfo(ISMLInfo)` and `setSMPURLProvider(ISMPURLProvider)` methods
* (ENTSOG) Added support for ENTSOG AS4 v4.0 profile (EdDSA/X25519 and ECDSA/ECDH-ES).
  See [#296](https://github.com/phax/phase4/issues/296)
  * New profile IDs `entsog4-eddsa` (primary) and `entsog4-ecdsa` (alternative)
  * New classes `ENTSOG4PMode` and `ENTSOG4CompatibilityValidator` for v4.0 specific PMode creation and validation
  * New sender builders `Phase4ENTSOGSender.builderEdDSA()` and `Phase4ENTSOGSender.builderECDSA()` for v4.0
  * Updated `Phase4ENTSOGHttpClientSettings` to prefer TLS 1.3 with fallback to TLS 1.2
  * The existing `entsog` profile ID and `Phase4ENTSOGSender.builder()` remain available for v3.6 backward compatibility

v4.4.1 - 2026-03-20
* Updated to peppol-commons 12.4.0
* (Peppol) This is the first version that prefers the new OpenPeppol SML URLs over the old EC SML ones for SMP lookups

v4.4.0 - 2026-03-19
* Added support for the **eDelivery AS4 2.0** specification (published December 2024 by the EC)
  * See [[Profile eDelivery2]] for further details
* New submodule `phase4-profile-edelivery2` with four profile variants:
  * `edelivery2-eddsa` and `edelivery2-eddsa-two-corner` for the Common Usage Profile (EdDSA/X25519)
  * `edelivery2-ecdsa` and `edelivery2-ecdsa-two-corner` for the Alternative Elliptic Curve Profile (ECDSA/ECDH-ES)
* New submodule `phase4-edelivery2-client` with `Phase4EDelivery2Sender` providing preconfigured builders for both profile variants
* New enum `ECryptoKeyAgreementMethod` for key agreement methods (ECDH-ES, X25519, X448)
* New enum `ECryptoKeyDerivationMethod` for key derivation functions (ConcatKDF, HKDF)
* New enum `ECryptoKeyWrapAlgorithm` for key wrap algorithms (AES-128/192/256, TripleDES)
* Extended `AS4CryptParams` with key agreement, key derivation, and key wrap fields
  * Added convenience methods `setEDelivery2KeyAgreementX25519()` and `setEDelivery2KeyAgreementECDHES()`
* Extended `AS4Encryptor` to support key agreement-based encryption (X25519/ECDH-ES + HKDF + AES KeyWrap) as an alternative to RSA-OAEP key transport
* Successfully tested against the EC eDelivery2 AS4 Security Validator
* Removed OSGi bundle support from all submodules - packaging changed from `bundle` to `jar`.
  The `Automatic-Module-Name` manifest entry is preserved for JPMS compatibility.

v4.3.2 - 2026-03-10
* Updated to ph-commons 12.1.4 improves certificate revocation check caching (independent of check date time)
* (Peppol) Extended the `Phase4PeppolSendingReport` with fields:
    * `c3SmpUrl` for the SMP URL as resolved from the DNS
    * `c3CertSubjectC` for the country code of the AP Certificate Subject determined from the SMP lookup
    * `lookupError` to summarize error details specific on SMP lookup
    * `lookupException` to summarize exception on SMP lookup - only occurs in combination with the `lookupError`
    * `lookupDurationMillis` to contain the duration of the SMP lookup in milliseconds
    * `sendingError` to summarize error details specific to AS4 sending
    * `sendingDurationMillis` to contain the duration of the AS4 sending in milliseconds
* (Peppol) The incoming message processor now correctly uses the configured receiption `IIdentifierFactory` from `Phase4PeppolDefaultReceiverConfiguration`

v4.3.1 - 2026-03-03
* The log lines on incoming messages about the signing and decrypting certificate now also includes the certificate issuer
* The `phase4-peppol-server-webapp` demo application was updated to have full outbound proxy support by default
* (Peppol) Added an undocumented, temporary configuration property to disable rejecting messages on non-compliance

v4.3.0 - 2026-02-17
* Extended the SPI method `IAS4IncomingMessageProcessorSPI.processAS4ResponseMessage` with a parameter `AS4ErrorList`.
  Backwards incompatible change
* (Peppol) Extended the SPI method `IPhase4PeppolIncomingSBDHandlerSPI.processAS4ResponseMessage` with a parameter `AS4ErrorList` and made it non-default.
  Backwards incompatible change
* Extended the interface method `IAS4RequestHandlerErrorConsumer.onAS4ErrorMessage` with an additional `IAS4IncomingMessageMetadata` parameter.
  Backwards incompatible change
* (Peppol) Receiving messages are checking for the layout of the `PartyInfo/From/PartyId` and `PartyInfo/To/PartyId` constraints 

v4.2.7 - 2026-02-13
* (Peppol) Improved the error handling on invalid `originalSender` and `finalRecipient` properties was improved.
  See [#356](https://github.com/phax/phase4/issues/356) - thx @mikkelbm
* (Peppol) Improved the verification of `FromPartyId` and `ToPartyId` on the sending side, to follow the Peppol Seat-ID regular expression.

v4.2.6 - 2026-02-02
* Added new class `AS4CertificateOnlySignatureTrustValidator` to verify signature verification only happens on certificates and not on public keys
* (Peppol) Introduced new class `Phase4PeppolAS4Servlet` that uses `AS4CertificateOnlySignatureTrustValidator`
* Extended `IAS4IncomingMessageState` with the possibility to store the signing and decrypting certificate reference type
* (Peppol) The default inbound Peppol processor added a check that both signing and decrypting certificates are provided as direct references
* (Peppol) The scheduled time to transmit reports to OpenPeppol can be customized.
  See [#355](https://github.com/phax/phase4/pull/355) - thx @alvarolivie

v4.2.5 - 2026-01-27
* (Peppol) The verification of Peppol Participant Identifier Values became more strict to be 100% aligned with the Peppol Policy for use of Identifiers 4.4.0
* Added the possibility to set the incoming unique ID in class `AS4IncomingMessageMetadata`
* Made method `AS4RequestHandler.getMessageMetadata()` public
* Made the CRL download more resilient (via ph-commons 12.1.2 update)
* The default revocation check was changed from "only CRL" to "CRL before OCSP" (via ph-commons 12.1.2 update)

v4.2.4 - 2026-01-13
* (Peppol) Changed the default identifier factory of `Phase4PeppolDefaultReceiverConfiguration` to `PeppolIdentifierFactory`
* (Peppol) Fixed the consistency check between AS4 `originalSender` and `finalRecipient` for case insensitivity
* (Peppol) Deprecated the possibility to disable the check that country C1 element is optional - the feature is required long time

v4.2.3 - 2026-01-08
* Inbound messages now log the certificate subject that signed the message
* Inbound messages now log the certificate subject that was used to decrypt the message
* (Peppol) The `PeppolCompatibilityValidator` got additional checks for AS4 Receipt consistency
* The PMode compatibility validators allow `http` as a protocol in all cases, not just if `GlobalDebug` debug mode is enabled
* (Peppol) Added an additional check, that the AS4 `originalSender` and `finalRecipient` match the SBDH Sender and Receiver
* (Peppol) The Peppol sending report in class `Phase4PeppolSendingReport` was extended to be able to keep the raw response in case of error
* (HR) The HR eDelivery sending report in class `Phase4HREdeliverySendingReport` was extended to be able to keep the raw response in case of error

v4.2.2 - 2025-12-16
* Updated to ph-commons 12.1.1
* Updated to BouncyCastle 1.83
* (HR) Fixed certificate parsing in `Phase4HREDeliveryServletMessageProcessorSPI` to not do extra Base64 decoding first

v4.2.1 - 2025-12-14
* (Peppol) The `PeppolUserMessageSBDHBuilder` now correctly applies the configured `payloadContentID`
* (HR) The `HREDeliveryUserMessageSBDHBuilder` now correctly applies the configured `payloadContentID`

v4.2.0 - 2025-12-09
* Updated to peppol-commons 12.3.0
* Class `AS4DecompressException` is now derived from `Phase4RuntimeException` instead of `RuntimeException`
* Introduced new class `Phase4IncomingException` especially for inbound error handling
* Changed the internal error hadling to use the new class `AS4Error` instead of `Ebms3Error`
* All APIs that were using `ICommonsList<AS4Error>` are now using `AS4ErrorList` - breaking change
* (HR) Made sure the received check is working, by explicitly relying on the BDXR metadata provider
* Extended the interface `IAS4IncomingMessageMetadata` to access the HTTP response status code
* All `*SendingReport` classes now have getters for all fields
* (DBNAlliance) Extended the sender builder to include the possibility to retrieve the technical contact from SMP query

v4.1.1 - 2025-11-24
* phase4 now tries to parse all messages received via HTTP, independent of the HTTP status code provided.
  Previously only messages using HTTP status code 2xx were parsed
* Introduced the new configuration property `phase4.http.response.accept.allstatuscodes` - by setting it to `false` phase4 will only process messages with HTTP status code 2xx as it did before  

v4.1.0 - 2025-11-16
* Updated to ph-commons 12.1.0
* Using JSpecify annotations
* (HR) Fixed check that `CollaborationInfo/AgreementRef` must not be present
* (HR) Fixed the mandatory check that incoming messages must have been encrypted.
  To the contrary - they must not be encrypted according to the HR AS4 spec.
* (HR) Using a constant payload ID and payload Mime Type `text/xml` (instead of `application/xml`)

v4.0.2 - 2025-11-12
* Updated to BouncyCastle 1.82
* Updated to wss4j 4.0.1
* Updated to peppol-commons 12.1.1
* Fixed cloning `SubjectCertConstraints` in signing parameters - so the annoying warning message "No Subject DN Certificate Constraints were defined.
  This could be a security issue" for Peppol is finally gone
* (HR) Added the new submodules `phase4-profile-hredelivery`, `phase4-hredelivery-client` and `phase4-hredelivery-servlet` to support the Croatian eDelivery variant 

v4.0.1 - 2025-09-09
* The usage of the configuration file `phase4.properties` and `private-phase4.properties` becomes deprecated.
  Use `application.properties` or `private-application.properties` instead.
  Support for these files will be removed in the next major release.
* (BDEW) Changed the default key identifier type for crypting.
  See [#332](https://github.com/phax/phase4/pull/332) - thx @beth-soptim
* Added specfic Domibus compatibility flag, because Domibus can't handle XSD timestamp with less then 3 fraction second digits.
  See [#335](https://github.com/phax/phase4/issues/335)

v4.0.0 - 2025-08-27
* Requires Java 17 as the minimum version
* Updated to ph-commons 12.0.0
* Updated to WSS4J 4.0.0
* Removed all deprecated methods marked for removal
* (EESPA) Removed submodule `phase4-profile-eespa` as GENA/EESPA members are supposed to use the Peppol Network

v3.2.2 - 2025-08-13
* Requires at least ph-web 10.5.0
* (Peppol) Added support for the Peppol PKI G3 (2025)
* (Peppol) The SMP client no longer tries a protocol upgrade to TLS automatically
* Any proxy configuration for `HttpClientSettings` can now differentiate between "http" and "https" target hosts

v3.2.1 - 2025-07-10
* Ensuring that the `mustUnderstand` attribute of SOAP is present in each ebMS `Messaging` element.
  See [#328](https://github.com/phax/phase4/issues/328) - thx @EnjoyPrasad
* Fixed a `NullPointerException` if no mandatory Security header is present

v3.2.0 - 2025-06-18
* Requires at least peppol-commons 11.0.0
* (Peppol) All traces of the Peppol Policy for use of Identifiers 4.2.0 were removed
* The exception class `Phase4Exception` was extended with a field, to indicate if retry is feasible or not
* Introduced the new sending status code `EAS4UserMessageSendResult.TRANSPORT_ERROR_NO_RETRY` for transport errors that won't benefit from retrying.
  See [#325](https://github.com/phax/phase4/issues/325) - thx @chamikaCN
* Added interface method `IAS4EndpointDetailProvider.getReceiverTechnicalContact()`
* (Peppol) Extended `Phase4PeppolSendingReport` to include a field on "C3 technical contact"
* (Peppol) Added `technicalContactConsumer` callback to `Phase4PeppolSender` to be able to add it to the sending report
* Ensuring that the `Timestamp` element is always provided in UTC (according to ebMS Core 3.0 spec)
* Improved the error propagation for XML error handling on synchronous responses.
  See [#324](https://github.com/phax/phase4/issues/324) - thx @chamikaCN

v3.1.1  - 2025-05-13
* (Peppol) Extended the `PeppolUserMessageBuilder` with methods to explicitly set the SBDH `MLS_TO` and `MLS_TYPE` parameters as needed by the MLS specification

v3.1.0  - 2025-05-11
* Requires at least peppol-commons 10.4.1
* (Peppol) Added method `IPhase4PeppolIncomingSBDHandlerSPI.processAS4ResponseMessage` passing the AS4 response message from `IAS4IncomingMessageProcessorSPI`
* (DBNAlliance) Added method `IPhase4DBNAllianceIncomingXHEHandlerSPI.processAS4ResponseMessage` passing the AS4 response message from `IAS4IncomingMessageProcessorSPI`
* (Peppol) Extended the `Phase4PeppolSendingReport` to contain the phase4 version in use
* (Peppol) Extended the `Phase4PeppolSendingReport` to contain the AS4 sending date time
* (Peppol) Extended the `PeppolUserMessageBuilder` with methods to explicitly set the SBDH `Standard` and `Type` elements as needed for non-XML payloads
* (Peppol) Disabled the strict SBDH checks when receiving non-XML payload inside the predefined `TextContent` or `BinaryContent` elements

v3.1.0-rc1 - 2025-04-29
* Requires at least peppol-commons 10.3.2
* Implemented the possibility to provide common log prefix and suffixes for all loggers.
  See [#312](https://github.com/phax/phase4/issues/312) - thx @chamikaCN
* The method `AbstractAS4MessageBuilder.finishFields` (and in all derived classes) now have an `AS4ResourceHelper` parameter
* (Peppol) Extended the `Phase4PeppolSendingReport` to contain the codelist status of Document Type and Process ID
* (Peppol) Class `Phase4PeppolServletMessageProcessorSPI` received built-in support for Peppol Policy for use of Identifiers 4.3.0
* (Peppol) Using the NAPTR based SMP lookup by default (according to Peppol Policy for use of Identifiers 4.4.0)
* (Peppol) The Peppol sender callback `sbdBytesConsumer` is now deprecated, to allow for larger message sizes and less memory consumption

v3.1.0-beta2 - 2025-04-14
* Requires at least peppol-commons 10.2.0
* (DBNAlliance) Client and server can successfully communicate with each other

v3.1.0-beta1 - 2025-04-12
* Requires at least ph-commons 11.2.1
* Requires at least ph-web 10.4.1
* Requires at least peppol-commons 10.2.0
* Moved class `HttpClientUrlDownloader` to ph-web/ph-httpclient
* (DBNAlliance) Moved class `Phase4DBNAllianceHttpClientSettings` to module `phase4-profile-dbnalliance` (backwards incompatible change)
* (DBNAlliance) Added new submodules `phase4-dbnalliance-servlet` and `phase4-dbnalliance-server-webapp` as easy-to-use server components

v3.0.7 - 2025-04-03
* Allowing to set certificate issuer constraints when verifying certificates.
  See [#307](https://github.com/phax/phase4/issues/307) - thx @beth-soptim
* PMode validation errors now lead to a correct AS4 Error Message instead of an HTTP 400.
  See [#313](https://github.com/phax/phase4/issues/313) - thx @taalexlistex
* (Peppol) Made sure that EN16931 validation artefacts are available before the Peppol rules (required for phive-rules 3.2.8 and later)
* Improved honouring `phase4.errormsg.include.stacktraces` configuration, in case SPI handler was throwing an exception
* Converting all SPI handler exceptions into AS4 error messages
* (Peppol) Class `AS4EndpointDetailProviderPeppol` now has support to use an SMP lookup based on Policy for use of Identifiers 4.3.0 (the default is still 4.2.0)
* The verification of received signature references was improved, so it does not expected the exactly equal object, but only an object with the same data.

v3.0.6 - 2025-03-06
* Updated to ph-web 10.4.x
* Updated to ph-oton 9.3.x
* If no Java SPI handlers are registered for handling an incoming message, and the production mode is enabled (`global.production` = `true`) than incoming messages are effectively rejected and not just logged and ignored
* A potentially wrong `Content-Type` response header in MIME encoded responses was fixed
* (BDEW) Avoid setting empty BDEW propperty values.  
* (DBNAlliance) Fixed invalid constants when using the predefined XHE handler
* (Peppol) Updated to eDEC Code Lists v9.1

v3.0.5 - 2025-02-06
* (EESPA) Deprecated the profile "EESPA", as they decided to use the Peppol Network
* (Peppol) Added class `Phase4PeppolSendingReport` to resemble a complete sending report for Peppol messages
* Added `IAS4IncomingMessageState.(get|has)(Signing|Decrypting)Certificate` methods to explicitly access the signing and decryption certificates for incoming messages
* Deprecated `IAS4IncomingMessageState.(get|has)UsedCertificate` for removal in favour of the new methods

v3.0.4 - 2025-02-03
* Updated to ph-commons 11.2.0
* (Peppol) Updated to peppol-commons 10.0.0
* Avoid unnecessary warning log entry, if a custom crypto factory is used.
  See [#295](https://github.com/phax/phase4/issues/295) - thx @koes-soptim

v3.0.3 - 2025-01-23
* (Peppol) Extended `Phase4PeppolReceiverConfiguration` and `Phase4PeppolDefaultReceiverConfiguration` with a Peppol AP CA Checker 

v3.0.2 - 2025-01-21
* Updated to BouncyCastle 1.80
* Updated to Apache HttpClient 5.4.x
* (Peppol) Updated to peppol-commons 9.7.x
* The default value for the configuration property `phase4.errormsg.include.stacktraces` was changed to `false` for security reasons
* Enumeration `EEbmsErrorSeverity` now implements `IHasID<String>`
* Deprecated `ICryptoSessionKeyProvider.INSTANCE_RANDOM_AES_128_GCM` and `INSTANCE_RANDOM_AES_256_GCM` in favour of the versions without `GCM` - see[#294](https://github.com/phax/phase4/pull/294) - thx @beth-soptim

v3.0.1 - 2024-12-06
* Updated to ph-commons 11.1.11
* Configuration properties can now use default values.
  See [#291](https://github.com/phax/phase4/discussions/291) - thx @piotr-dajlido
* Added getter and setter for `IAS4SignalMessageValidationResultHandler` to `AbstractAS4PullRequestBuilder` and `AbstractAS4UserMessageBuilder`.
  See [#220](https://github.com/phax/phase4/issues/220) - thx @problemzebra2
* Added a check on message reception that the encryption and signature algorithms from the PMode are actually used
* Added new default `ICryptoSessionKeyProvider` instances for AES-128-GCM and AES-256-GCM.
  See [#289](https://github.com/phax/phase4/discussions/289) - thx @piotr-dajlido
* Added class `Phase4RuntimeException`
* Return values of `AS4KeyStoreDescriptor.createFromConfig` may now be nullable
* The constructors of class `AS4CryptoFactoryConfiguration` now throw a `Phase4RuntimeException` if there is a keystore misconfiguration
* (Peppol) Added possibility to customize the Identifier Factory to be used for SBDH parsing via `Phase4PeppolDefaultReceiverConfiguration.setSBDHIdentifierFactory` and `Phase4PeppolReceiverConfigurationBuilder.sbdhIdentifierFactory`.
  The default is `SimpleIdentifierFactory` for backwards compatibility.
* (BDEW) Added possibility to define `BDEWApplicationReference`.
  See [#292](https://github.com/phax/phase4/pull/292) - thx @beth-soptim  

v3.0.0 - 2024-11-17
* Updated to WSS4J 3.0.4
* Included received HTTP headers in `IAS4IncomingMessageMetadata` JSON representation

v3.0.0-rc1 - 2024-11-10
* Updated to xmlsec 3.0.5
* Updated to ph-commons 11.1.10
* (Peppol) Updated to peppol-commons 9.6.0
* Removed the `phase4-spring-boot-demo` submodule in favour of https://github.com/phax/phase4-peppol-standalone
* (Peppol) Added new class `Phase4PeppolReceiverConfigurationBuilder` to build `Phase4PeppolReceiverConfiguration` objects
* (Peppol) Removed the overload `Phase4PeppolDefaultReceiverConfiguration.getAsReceiverCheckData(X509Certificate)` created in beta6 in favour of the builder
* Removed the interfaces `IAS4TrustStoreDescriptor` and `IAS4KeyStoreDescriptor` (added in beta2) in favour of `ITrustStoreDescriptor` and `IKeyStoreAndKeyDescriptor` from ph-commons
* The classes `AS4KeyStoreDescriptor` and `AS4TrustStoreDescriptor` (added in beta2) are only shells to provide phase4 specific setup
* (Peppol) Made the AP certificate checker in the Peppol sender builder customizable

v3.0.0-beta6 - 2024-11-04
* (Peppol) Added new overload of `Phase4PeppolDefaultReceiverConfiguration.getAsReceiverCheckData(X509Certificate)`
* Added new methods `IAS4IncomingMessageState.getCryptoFactorySign()` and `getCryptoFactoryCrypt()`

v3.0.0-beta5 - 2024-11-04
* Updated to BouncyCastle 1.79.0
* Fixed an exception when using `AS4Configuration` and the default configuration properties were missing.

v3.0.0-beta2 - 2024-10-25
* Moved classes to different packages without changing the internals.
  See [[Migrations]] for details
* The configuration files `private-crypto.properties` and `crypto.properties` are also deprecated.
  Please move the properties to `application.properties`, environment variables or Java system properties instead.
* Added verification of AS4 Receipt XMLDSig "Reference" objects against the ones sent out in the User Message.
  See [#220](https://github.com/phax/phase4/issues/220) - thx @problemzebra2
* Added new interface `IAS4SignalMessageValidationResultHandler` to customize the result handling of DSig reference verification
* The internal configuration object now needs to implement `IConfigWithFallback` instead of just `IConfig`
* Implementations of `IAS4CryptoFactory` now need to implement ´getKeyPasswordPerAliasCharArray` instead of `getKeyPasswordPerAlias`
* Created new class `AS4CryptoFactoryConfiguration` to replace `AS4CryptoFactoryProperties` as the default AS4 crypt factory
* Deprecated classes `AS4CryptoFactoryProperties` and `AS4CryptoProperties` in favour of `AS4CryptoFactoryConfiguration`
* Added new class `AS4KeyStoreDescriptor` to describe the parameters of a key store
* Added new class `AS4TrustStoreDescriptor` to describe the parameters of a trust store
* The internal AS4 configuration is now based on the `IConfigWithFallback` interface
* Support for a default AS4 profile inside the AS4 Profile Manager was removed in the favour of the configuration property `phase4.default.profile` (previously called `phase4.profile`)
* The "as4ProfileID" field is now mandatory when using the AS4 sender builder
* The AS4 sender builder no longer overwrites the PMode Resolver if an AS4 profile is set, but makes sure a PMode resolver is present
* The `AS4DefaultPModeResolver` no longer creates a default PMode if no AS4 profile is present
* Class `AbstractAS4PullRequestBuilder` can now also handle a specific PMode ID
* Added class `AS4IncomingProfileSelectorConstant`
* Improved default handling of inbound AS4 Profile selection to automatically use the sending Profile
* Added new EdDSA algorithms to `ECryptoAlgorithmSign`
* Added new key encrypt algorithms in `ECryptoKeyEncryptionAlgorithm`

v3.0.0-beta1 - 2024-09-20
* Moved classes to different packages without changing the internals.
  See [[Migrations]] for details
* (BPC) Removed the profile `phase4-profile-bpc` in favour of `phase4-profile-dbnalliance` 
* Removed all deprecated methods marked for removal
* Added possibility to Dynamically set responder address.
  See [#233](https://github.com/phax/phase4/issues/233) - thx @koes-soptim
* Added new classes `IAS4IncomingReceiverConfiguration` and `AS4IncomingReceiverConfiguration` for receiver checks
* (Peppol) Added a "/peppol-status" status endpoint to the demo application.
  See [#215](https://github.com/phax/phase4/issues/215) - thx @RichardVanMaaren
* (EuCtp) Renamed class `EuCtpPullRequestBuilder` to `AbstractEuCtpPullRequestBuilder` and made abstract.
  Use `Phase4EuCtpSender.builderPullRequest ()` instead
* (EuCtp) Renamed method `Phase4EuCtpSender.builder` to `builderUserMessage`
* Added new method `IAS4IncomingMessageState.getEffectiveDecryptedSoapDocument`
* Added getters for nearly all sender builder properties
* If an AS4 Receipt does not contain non-repudiation information, it now contains the original user message wrapped, to stay XSD compliant
* The class `AS4ClientReceipt` can now also take an outside RefToMessageId.
  See [#267](https://github.com/phax/phase4/pull/267) - thx @sywong2000
* The AS4 Timestamp manager is now limiting the precision to milliseconds to ensure safe XML serializability.
* Added new class `Ebms3UserMessageMarshaller` to solely serialize the `UserMessage` object

v2.9.3 - 2025-04-03 (backport)
* Improved honouring `phase4.errormsg.include.stacktraces` configuration, in case SPI handler was throwing an exception
* Converting all SPI handler exceptions into AS4 error messages

v2.9.2 - 2025-02-13 (backport)
* (BDEW) Added possibility to define `BDEWApplicationReference`.
  See [#292](https://github.com/phax/phase4/pull/292) and [#29[(https://github.com/phax/phase4/issues/298) - thx @beth-soptim and @koreiffer

v2.9.1 - 2025-02-11 (backport)
* Updated to BouncyCastle 1.80
* Updated to Apache HttpClient 5.4.x
* Updated to ph-commons 11.2.x
* Updated to Peppol Commons 10.0.x
* (EESPA) Deprecated the profile "EESPA", as they decided to use the Peppol Network
* Added `IAS4IncomingMessageState.(get|has)(Signing|Decrypting)Certificate` methods to explicitly access the signing and decryption certificates for incoming messages
* Deprecated `IAS4IncomingMessageState.(get|has)UsedCertificate` for removal in favour of the new methods
* If no Java SPI handlers are registered for handling an incoming message, and the production mode is enabled (`global.production` = `true`) than incoming messages are effectively rejected and not just logged and ignored 

v2.9.0 - 2024-11-28
* Updated to BouncyCastle 1.79.0
* Updated to WSS4J 3.0.4
* Updated to xmlsec 3.0.5
* Updated to ph-commons 11.1.10
* (Peppol) Updated to peppol-commons 9.6.0
* Removed the special change V3 annotation, as V3 is out now
* Added new methods `IAS4IncomingMessageState.getCryptoFactorySign()` and `getCryptoFactoryCrypt()`

v2.8.6 - 2024-10-03
* (DBNAlliance) Fixed an exception in the sender builder, if the XHE payload was created on the outside.
* Class `AS4OutgoingAttachment` and the builder can now deal with custom properties.
  See [#276](https://github.com/phax/phase4/discussions/276) - thx @piotr-dajlido 

v2.8.5 - 2024-09-17
* (Peppol) Updated to phive 10.x and phive-rules 3.2.x

v2.8.4 - 2024-09-12
* Using BouncyCastle `bcjmail` artefact instead of `bcmail` to use the Jakarta namespace correctly.
  See [#271](https://github.com/phax/phase4/issues/271) - thx @problemzebra2

v2.8.3 - 2024-09-10
* Updated to ph-commons 11.1.8 making sure the `Content-Type` HTTP header only uses a single space as separator between parameters

v2.8.2 - 2024-08-23
* Added support for selecting AS4 profile on sending.
  See [#244](https://github.com/phax/phase4/issues/244)
* Improved the overall AS4 `Content-Type` header.
  See [#263](https://github.com/phax/phase4/issues/263)
* Added some sanity methods in `AS4XServletHandler`

v2.8.1 - 2024-08-13
* (Peppol) Extended client builder by adding `smpClient` overload including the wildcard selection mode

v2.8.0 - 2024-07-30
* Extended the UserMessage builder to be able to set the AgreementRef "type" value.
  See [#243](https://github.com/phax/phase4/pull/243) - thx @sywong2000
* (Peppol) Updated to dnsjava 3.6.0 fixing CVE-2024-25638
* (Peppol) Updated to peppol-reporting 3.0.0
* (Peppol) Updated to Peppol eDEC Code Lists v8.9
* (EuCtp) Added new AS4 profiles for "EU CTP" supporting the exchange of messages in customs.
  See [#39](https://github.com/phax/phase4/pull/239) - thx @jonrios
* (BDEW) Extended the PMode configuration for the BDEW profile.
  See [#251](https://github.com/phax/phase4/pull/251) - thx @koreiffer
* (DBNAlliance) improved the DBNAlliance client to create the XHE.
  See [#247](https://github.com/phax/phase4/pull/247) - thx @robinsongarciax

v2.7.7 - 2024-05-24
* Updated to peppol-commons 9.4.0
* (DBNAlliance) Added new submodule `phase4-dbnalliance-client`
* Renamed the AS4 profile names for the EESPA module to "GENA".
  The AS4 profile IDs are unchanged.
* Added new `ICryptoSessionKeyProvider.INSTANCE_RANDOM_AES_256` constant
* (BPC) Deprecated the BPC PMode classes

v2.7.6 - 2024-05-07
* Updated to BouncyCastle 1.78
* (BDEW) Increased the compliance of the validator to check for EMT/MAKO certificates.
  See [#235](https://github.com/phax/phase4/pull/235) - thx @problemzebra2
* Extended API to support `AgreementRef/@type` attribute as well.
  See [#238](https://github.com/phax/phase4/pull/238) - thx @sywong2000
* In case a reception SPI processor returned a failure without an error message, a default error message with code `EBMS:0004` is returned.

v2.7.5 - 2024-03-29
* Updated to WSS4J 3.0.3
* Updated to xmlsec 3.0.4
* Updated to ph-commons 11.1.5
* Ensured Java 21 compatibility
* Added new class `Ebms3SignalMessageMarshaller` to easy the logging of `Ebms3SignalMessage` messages
* Added new configuration property `phase4.errormsg.include.stacktraces` to be able to disable stack traces in AS4 Error messages.
  See [#225](https://github.com/phax/phase4/issues/225)
* Started more structured logging around specific activity sections.
  See [#219](https://github.com/phax/phase4/issues/219) - thx @Stefan4112

v2.7.4 - 2024-01-29
* (Peppol) Updated to peppol-reporting 2.2.2
* (Peppol) Fixed the `ErrorDetail` value, if a participant is not serviced by an AP ([Peppol AS4 profile section 4.4](https://docs.peppol.eu/edelivery/as4/specification/#_feedback_when_receiver_is_not_serviced))
* (Peppol) Moved class `Phase4PeppolHttpClientSettings` from `com.helger.phase4.peppol` to `com.helger.phase4.profile.peppol` in module `phase4-profile-peppol` 
* (Peppol) Added new class `PeppolCRLDownloader` to allow the CRL download via Apache HttpClient for easier customization
* Backported change from commit https://github.com/mmpaszkowski/phase4/commit/72673b63320a3f621acc4009f59e62319760d6d9

v2.7.3 - 2024-01-23
* (Peppol) Updated to peppol-commons 9.3.0
* The `IAS4IncomingMessageMetadata` now also contains the HTTP headers of the source request
* Fixed a typo in an error message.
  Used that to further improve the specific error messages.
  See [#211](https://github.com/phax/phase4/pull/211) - thanks @problemzebra2
* (Peppol) Extended `Phase4PeppolReceiverCheckData` with the SMP wildcard lookup selection mode
* (Peppol) Incoming messages can now also checked using the Wildcard lookup.
  Added `Phase4PeppolServletConfiguration.setWildcardSelectionMode` to configure this.
  See [#209](https://github.com/phax/phase4/issues/209) - thanks @sakasaka19

v2.7.2 - 2024-01-10
* (Peppol) Updated to peppol-commons 9.2.3
* (Peppol) The default revocation check method for Peppol was changed from `OCSP` to `CRL_BEFORE_OCSP` to work around the issue mentioned at https://github.com/phax/phase4/issues/124#issuecomment-1884441835.
  Use `CertificateRevocationChecker.setRevocationCheckMode (ERevocationCheckMode)` to change the default value in your code.

v2.7.1 - 2024-01-09
* (Peppol) Updated to peppol-commons 9.2.2
* (Peppol) Added a signing certificate revocation check when receiving Peppol messages
* (Peppol) Via `Phase4PeppolServletConfiguration.setCheckSigningCertificateRevocation(boolean)` the signing certificate revocation check can be disabled globally 
* (Peppol) Via `Phase4PeppolServletConfiguration.setCheckSBDHForMandatoryCountryC1(boolean)` the check for the mandatory `COUNTRY_C1` Peppol SBDH element can be disabled globally

v2.7.0 - 2024-01-07
* (Peppol) Updated to peppol-commons 9.2.0
    * All occurrences of `PeppolSBDHDocument` need to be changed to `PeppolSBDHData`
    * The "Country C1" field is now always mandatory 
* (DBNAlliance) Added new AS4 profile "DBN Alliance". See [#200](https://github.com/phax/phase4/pull/200) - thanks @ri4a
* (Peppol) Removed the date check for the mandatoriness of the "Country C1" field in the Peppol SBDH when sending out messages
* (Peppol) Fixed an invalid `@Nonnull` annotation at `IPhase4PeppolCertificateCheckResultHandler`. See [#206](https://github.com/phax/phase4/issues/206) - thanks @Florianisme
* AS4 Error Messages are signed if possible, but it is still possible that unsigned error messages are returned. See [#188](https://github.com/phax/phase4/issues/188) - thanks @problemzebra2; also affects [Oxalis-AS4#205](https://github.com/OxalisCommunity/Oxalis-AS4/issues/205)

v2.6.0 - 2023-12-07
* (Peppol) Updated to peppol-reporting 2.2.0
* (BDEW) For the BDEW profile the ping messages are now passed into the custom SPI handler. See [#175](https://github.com/phax/phase4/discussions/175) - thanks @problemzebra2
* (Peppol) Added a new parameter to `IPhase4PeppolIncomingSBDHandlerSPI.handleIncomingSBD` to be able to provide better error messages. (backward incompatible change) See [#196](https://github.com/phax/phase4/issues/196)
* Improved the internal error handling, so that EBMS errors are propagated with more details. (backward incompatible change) See [#198](https://github.com/phax/phase4/issues/198) - thx @arj03

v2.5.2 - 2023-11-15
* Updated to BouncyCastle 1.77
* Updated to WSS4J 3.0.2
* (Peppol) Updated to peppol-reporting 2.1.6 containing the updated Schematron rules for EUSR and TSR
* (BDEW) Improved the BDEW PMode validator etc. See [#187](https://github.com/phax/phase4/pull/187) and [#190](https://github.com/phax/phase4/pull/190) - thanks @koes-soptim
* The classes `AbstractAS4IncomingDumperWithHeaders` and `AbstractAS4OutgoingDumperWithHeaders` can now configure if headers should be dumped or not

v2.5.1 - 2023-10-27
* Added a parameter to enforce the packaging in MIME messages, even if no attachment is present. See [#186](https://github.com/phax/phase4/discussions/186) - thanks @problemzebra2
* Fixed an error that if no payload is present no encryption will be performed

v2.5.0 - 2023-10-25
* (Peppol) Updated to peppol-reporting 2.1.4 containing the updated Schematron rules for EUSR and TSR
* Added the missing call to `IAS4ProfileValidator.validateSignalMessage`
* (BDEW) Fixed the ID type for BDEW participants. See [#178](https://github.com/phax/phase4/discussions/178) - thanks @problemzebra2
* (BDEW) Made the payload check for BDEW optional. See [#180](https://github.com/phax/phase4/issues/180) - thanks @problemzebra2
* Added new SPI interface `com.helger.phase4.incoming.spi.IAS4IncomingMessageProcessingStatusSPI` to be used as a callback for incoming message processing start and end 
* Added a possibility to verify the TLS client certificate via the AS4 profile. See [#182](https://github.com/phax/phase4/issues/182) - thanks @problemzebra2
* Extended the API of `IAS4SignalMessageConsumer.handleSignalMessage` with `IAS4IncomingMessageMetadata`. (backward incompatible change) See [#177](https://github.com/phax/phase4/issues/177) - thanks @sopgreg
* Extended the API of `IAS4UserMessageConsumer.handleUserMessage` with `IAS4IncomingMessageMetadata` for consistency. (backward incompatible change)

v2.4.0 - 2023-09-26
* Updated to peppol-reporting 2.1.3 containing the updated Schematron rules for EUSR and TSR
* The BDEW sender client sets a the `agreementRef` value to `https://www.bdew.de/as4/communication/agreement` by default
* Added new enum `ECryptoMode` to differentiate between sign/encrypt and verify/decrypt
* Added a mandatory `ECryptoMode` parameter to `IAS4CryptoFactory.getCrypto(...)`
* Fixed a regression introduced in v2.2.2 that affects BDEW and ENTSOG - the payload parameters are set correctly again. See [#172](https://github.com/phax/phase4/discussions/172) - thanks @problemzebra2

v2.3.0 - 2023-09-20
* Updated to phive 9.x
* Deprecated `AS4MessageProcessorResult.createFailure(String)` in favour of `AS4MessageProcessorResult.createFailure()`. See [issue #162](https://github.com/phax/phase4/issues/162) - thanks @sopgreg
* Deprecated `AS4SignalMessageProcessorResult.createFailure(String)` in favour of `AS4SignalMessageProcessorResult.createFailure()`. See [issue #162](https://github.com/phax/phase4/issues/162) - thanks @sopgreg
* Extended the `AS4UserMessage.create` message to also include the optional MPC parameter
* Peppol incoming handler denies messages that are not signed and encrypted
* Fixed the default BDEW crypting key identifier. See [issue #167](https://github.com/phax/phase4/issues/167) - thanks @problemzebra2
* Extended the `IAS4IncomingSecurityConfiguration` interface to include the full `AS4SigningParams` and `AS4CryptParams` objects. See [#165](https://github.com/phax/phase4/discussions/165) and [issue #166](https://github.com/phax/phase4/issues/166) - thanks @sopgreg and @problemzebra2
* The method `AS4ProfileSelector.getAS4ProfileID ()` now also falls back to `IAS4ProfileManager.getDefaultProfileOrNull()`  

v2.2.2 - 2023-09-12
* Updated to peppol-commons 9.0.8
* The "Certificate Consumer" in the Peppol client is now also invoked, when `.checkReceiverAPCertificate(false)` is called
* The class `AbstractENTSOGUserMessageBuilder` is now derived from `AbstractAS4UserMessageBuilderMIMEPayload` and yet customization of the attachment part works
* The class `AbstractBDEWUserMessageBuilder` is now derived from `AbstractAS4UserMessageBuilderMIMEPayload` and yet customization of the attachment part works
* Added new interface `IAS4SendingDateTimeConsumer` to determine the effective sending date and time
* Made the determination of the effective sending date and time more consistent
* In the Peppol client, the country code of C1 will be checked for mandatoriness from 1.1.2024 onwards
* Added new interface `IWSSecSignatureCustomizer` to customize created `WSSecSignature` objects. Handle with care
* Added support for Peppol Reporting via the `peppol-reporting-api` project as defined in https://github.com/phax/peppol-reporting 

v2.2.1 - 2023-08-20
* Updated to ph-oton 9.2.0 for reduced dependencies
* Reduced defined versions in the parent-pom and moved it to the module POMs where applicable

v2.2.0 - 2023-08-20
* Allowing separate `IAS4CryptoFactory` configurations for signing/signature verification and encrypting/decrypting. See [issue #139](https://github.com/phax/phase4/issues/139) - thanks @sopgreg
    * Most internal APIs that previously took one parameter for "cryptoFactory" now take two parameters for "cryptoFactorySign" and "cryptoFactoryCrypt"
* Removed `IAS4CryptoFactory.isAllowRSA15KeyTransportAlgorithm()`
    * The configuration property `org.apache.wss4j.dom.handler.RequestData.allowRSA15KeyTransportAlgorithm` is no longer supported
    * As an alternative the interface `IAS4DecryptParameterModifier` was introduced to allow even more fine-grained customization
* Improved the unique PMode determination, by comparing all fields of Initiator and Responder. See [issue #118](https://github.com/phax/phase4/issues/118) - thanks @sopgreg
* Removed the `Serializable` interface from objects where it is not needed
* The interface `IPModeIDProvider` now relies on the `PModeParty` of initiator and responder instead on the ID only
* Allowed an external customization of the `WSSConfig` object created for decryption. See [issue #150](https://github.com/phax/phase4/issues/150) - thanks @sopgreg
    * This and the `RequestData` object can be customized via a callback using `IAS4DecryptParameterModifier` 

v2.1.5 - 2023-08-03
* Reverted the incorrect use of the Binary Security Token value type "#X509PKIPathv1" for Peppol and others (introduced in v2.1.3). Only BDEW needs this. See [Discussion #149](https://github.com/phax/phase4/discussions/149) - thanks to @binaradarsha

v2.1.4 - 2023-08-01
* Updated to WSS4J 3.0.1
* Updated to ph-commons 11.1
* Add a possibility to customize the `signingParams` and `cryptParams` in `AbstractAS4MessageBuilder`
* Made the Java security Provider for encryption customizable
* Increased customizability of security configuration

v2.1.3 - 2023-07-13
* Updated to BouncyCastle 1.75
* Improved support for the COUNTRY_C1 field in Peppol SBDH
* Added a consistency check to avoid that pre-built SBD documents are used with the plain Peppol sender builder
* The BinarySecurityToken for signed AS4 messages now uses the `ValueType` of `...#X509PKIPathv1` by default
* The default response timeout for Peppol client messages was changed from 5 minutes to 2 minutes to reflect SLA changes
* Added new interface `IAS4IncomingSecurityConfiguration` to customize `AS4RequestHandler` security configuration

v2.1.2 - 2023-06-06
* Made the session key provider for AS4 encryption session keys customizable
* Made some backwards incompatible changes to the API of `BDEWPayloadParams` so that it is chainable

v2.1.1 - 2023-05-26
* Updated to Spring Boot 3.1.0 fixing CVE-2023-20883
* Requires at least peppol-commons 9.0.6
* Added support for the COUNTRY_C1 field in Peppol SBDH

v2.1.0 - 2023-04-30
* Requires at least ph-commons 11.0.4
* Requires at least peppol-commons 9.0.4
* Added new submodules `phase4-profile-bdew` and `phase4-bdew-client` to support the German BDEW profile for the gas industry. See [PR #122](https://github.com/phax/phase4/pull/122) - thanks to @sopgreg 
* Added interface `IAS4PModeAwareCryptoFactory` to make keystore / truststore decisions based on the selected PMode. See [PR #121](https://github.com/phax/phase4/pull/121) - thanks to @sopgreg 
* Deprecated class `EXMLDSigDocumentType`
* Avoid closing the dumping `OutputStream` more then once. See [issue #120](https://github.com/phax/phase4/issues/120)
* Fixed support for Surrogate characters for e.g. Japanese

v2.0.0 - 2023-04-13
* Updated to xmlsec 3.0.2
* Using XML marshalling based on `GenericJAXBMarshaller` instead of separate reader/writer classes
* The paths of the internal XML schemas have changed to contain `external/`

v2.0.0-RC1 - 2023-02-24
* Using Java 11 as the baseline
* Using **Servlet API 5.0.0** as the baseline: **JakartaEE 9, Java 11+, Apache Tomcat v10.0.x, Jetty 11.x**
* Using Eclipse Angus 2.0.x
* Updated to xmlsec 3.0.1
* Updated to WSS4J 3.0.0
* Updated to ph-commons 11
* Updated to Spring Boot 3.0.x
* Removed deprecated classes and methods
* Renamed class `Phase4OutgoingAttachment` to `AS4OutgoingAttachment`
* Renamed class `IManagerFactory` to `IAS4ManagerFactory`
* Renamed class `ManagerFactoryInMemory` to `AS4ManagerFactoryInMemory`
* Renamed class `ManagerFactoryPersistingFileSystem` to `AS4ManagerFactoryPersistingFileSystem`
* Renamed class `Phase4Sender` to `AS4Sender`
* Renamed class `Phase4KeyStoreCallbackHandler` to `AS4KeyStoreCallbackHandler`
* Added new base interfaces `ICryptoAlgorithm(C14N|Crypt|Sign|SignDigest)` for future usage
* Added new enum entry `ECryptoKeyIdentifierType.ISSUER_SERIAL_QUOTE_FORMAT`
* Added support for new signing algorithms (`ECDSA with SHA (256|384|512)`, `RSA with SHA (256|384|512) and MGF1` and `RSA with SHA3 (256|384|512) and MGF1`)
* Enabled the variable replacement in the default configuration properties

v1.4.6 - 2025-02-10 (backport)
* Updated to wss4j to 2.4.3
* Updated to xmlsec to 2.3.5
* (EESPA) Deprecated the profile "EESPA", as they decided to use the Peppol Network
* Added `IAS4IncomingMessageState.(get|has)(Signing|Decrypting)Certificate` methods to explicitly access the signing and decryption certificates for incoming messages
* Deprecated `IAS4IncomingMessageState.(get|has)UsedCertificate` for removal in favour of the new methods
* If no Java SPI handlers are registered for handling an incoming message, and the production mode is enabled (`global.production` = `true`) than incoming messages are effectively rejected and not just logged and ignored 

v1.4.5 - 2024-01-17 (backport)
* Updated to Spring Boot 2.7.18
* Updated to xmlsec to 2.3.4
* Updated to wss4j to 2.4.2
* Updated to Log4J to 2.22.1
* (Peppol) Added a signing certificate revocation check when receiving Peppol messages
* (Peppol) Via `Phase4PeppolServletConfiguration.setCheckSigningCertificateRevocation(boolean)` the signing certificate revocation check can be disabled globally 

v1.4.4 - 2023-05-26 (backport)
* Updated to Spring Boot 2.7.12 fixing CVE-2023-20883
* Requiring peppol-commons 8.8.6
* Updated to ph-commons 10.2.4 fixing the issue with surrogate characters. [See #123](https://github.com/phax/phase4/discussions/123)
* Enabled the variable replacement in the default configuration properties. [See #128](https://github.com/phax/phase4/discussions/128)

v1.4.3 - 2023-01-12
* Updated to xmlsec 2.3.2
* Added new class `Phase4PeppolClientException` for more control over error message handling

v1.4.2 - 2022-12-27
* Updated to peppol-commons 8.8.1
* Added new submodule `phase4-eudamed-client` that offers a specific client builder for the CEF profile 
* Fixed an NPE in `AS4RawResponseConsumerWriteToFile` when the file could not be opened for writing
* Allow RSA 1.5 Key Transport Algorithm in WSS4J
* Added another overload of `Phase4PeppolSender.Builder.payload(IHasInputStream)` to be more memory efficient
* Extended API of `EAS4MessageMode` with `isRequest` and `isResponse` methods
* Extended API of `AS4IncomingMessageMetadata` to include the request AS4 message ID, if this is for a response message

v1.4.1 - 2022-10-21
* Updated to BouncyCastle 1.72 using the new artefact names `bc*-jdk18on` (instead of the old `bc*-jdk15on`)
* Included a small change in `IAS4CryptoFactory` that allows to make the key password flexible per chosen alias
* Extended the API in `AS4RawResponseConsumerWriteToFile` to have a callback that receives opened files

v1.4.0 - 2022-08-17
* Updated to Apache HttpClient v5.x - incompatible change
* Updated to peppol-commons 8.8.0
* Updated to ph-web 9.7.1
* Needed to make the `HttpMimeMessageEntity` constructor protected - use the static `create` method instead

v1.3.10 - 2022-08-17
* Updated to peppol-commons 8.7.6 with Peppol Code Lists v8.2
* Extended API of `AbstractPeppolUserMessageBuilder` to disable the AP receiver certificate check
* Extended API of `AbstractAS4MessageBuilder` to provide a custom `IHttpPoster` implementation
* The `httpRetrySettings` of the sending builder are not correctly honoured and not overwritten by the PMode settings

v1.3.9 - 2022-05-25
* Updated to xmlsec 2.3.1
* Updated to peppol-commons 8.7.5 with Peppol Code Lists v8.1
* Improved the ENTSOG profile to remove some checks

v1.3.8 - 2022-05-06
* Reverted the change to try to use TLS 1.3 connections. See [issue #80](https://github.com/phax/phase4/issues/80). Thx @Florianisme

v1.3.7 - 2022-05-04
* Updated the callback interface of `AS4DumpReader` to be able to decrypt all attachments
* The Peppol, BPC and ENTSOG profile now also try to use TLS 1.3 connections
* Added new submodule `phase4-profile-eespa` to support the EESPA AS4 profile
* Deprecated class `Phase4PeppolServlet` in favour of `AS4Servlet` because they do the same thing

v1.3.6 - 2022-04-02
* Moved all the documentation into a Wiki for better structuring of information
* Added new submodule `phase4-profile-bpc` to support the BPC market pilot
* Added support for a CEF two-corner profile. See [issue #79](https://github.com/phax/phase4/issues/79). Thx @Nagendra-Naidu1629
* Increased the debug logging for the sample Peppol Server application
* The data type of `PModeReceptionAwareness.RetryIntervalMS` was changed from `int` to `long`

v1.3.5 - 2021-12-21
* Updated to Log4J 2.17.0 for security reasons (CVE-2021-45105) - see https://logging.apache.org/log4j/2.x/security.html

v1.3.4 - 2021-12-14
* Updated to Log4J 2.16.0 for security reasons (CVE-2021-45046) - see https://www.lunasec.io/docs/blog/log4j-zero-day/

v1.3.3 - 2021-12-10
* Updated to Log4J 2.15.0 for security reasons (CVE-2021-44228) - see https://www.lunasec.io/docs/blog/log4j-zero-day/
* Updated to WSS4J 2.4.0
* Updated to xmlsec 2.3.0
* Fixed a typo in method name of class `AbstractPeppolUserMessageBuilder` (missing `p` of `endpoint`)
* Fixed the interface name from `IPhase4PeppolValidatonResultHandler` to `IPhase4PeppolValidationResultHandler`. See [issue #68](https://github.com/phax/phase4/issues/68).
* Updated the Maven JAXB2 plugin so that it also build with Java 17

v1.3.2 - 2021-09-27
* Updated to ph-web 9.6.1
* Updated to phive-rules 2.1.7
* Updated to xmlsec 2.2.3 (security fix)
* Allowing to set the "RefToMessageId" in the client sender builders
* Improved the error handling of `ISOAPHeaderElementProcessor` invocations. See [issue #52](https://github.com/phax/phase4/issues/52).

v1.3.1 - 2021-05-21
* Updated to xmlsec 2.2.2
* Added the possibility to provide the content ID in the Peppol AS4 sender
* Changed the layout of the default, random Content-IDs to match RFC 822
* The error handling of the SPI invocations was improved
* `AS4MessageProcessorResult.createFailure` now also takes empty arguments
* Extended the internal API of `AS4XServletHandler` to make calls from the outside simpler
* Added a new class `AS4DumpReader` that can be helpful in reading dumped ".as4in" messages at a later point in time

v1.3.0 - 2021-05-02
* Updated to ph-commons 10.1
* Moved the classes `AS4IncomingDumperFileBased`, `AS4OutgoingDumperFileBased` and `AS4RawResponseConsumerWriteToFile` from package `com.helger.phase4.servlet.dump` to package `com.helger.phase4.dump`. The old classes remain there, but deprecated.
* `IAS4IncomingDumper.onEndRequest` is only called if `onNewRequest` returned a non-null stream
* Improved logging in case of failed sending prerequisites
* Changed from `Offset(Date|Time|DateTime)` to `XMLOffset(Date|Time|DateTime)` where the message exchange is affected
* The JAXB implementation must now explicitly be added to an application `pom.xml` e.g. like this:
```xml
<dependency>
<groupId>com.sun.xml.bind</groupId>
<artifactId>jaxb-impl</artifactId>
</dependency>
```
    
* v1.2.0 - 2021-03-28
* Added the response AS4 Message ID as parameter to `IAS4ServletMessageProcessorSPI.processAS4ResponseMessage`
* Renamed class `EAS4IncomingMessageMode` to `EAS4MessageMode`
* Extended `IAS4OutgoingDumper` API with an `EAS4MessageMode` param
* Extended the `IAS4MessageState` with "ref to message ID" and "message timestamp"

v1.1.1 - 2021-03-23
* Made the AS4 message ID suffix customizable (see [issue #50](https://github.com/phax/phase4/issues/50)) using `MessageHelperMethods.setCustomMessageIDSuffix(String)`

v1.1.0 - 2021-03-22
* Updated to ph-commons 10
* Changed from `Local(Date|Time|DateTime)` to `Offset(Date|Time|DateTime)` where the message exchange is affected

v1.0.0 - 2021-03-10
* Updated to phive-rules 2.0.5 with the more lightweight Peppol validation
* Changed the default timeout of the Peppol HTTP settings from 100 seconds to 300 seconds (5 minutes) to comply with the TIA requirements
* Added new submodule `phase4-spring-boot-demo` kindly provided by [@jmrleal](https://github.com/jmrleal) from [Opensoft](https://www.opensoft.pt)

v1.0.0-rc1 - 2021-02-17
* Updated to peppol-commons 8.4.0
* The configuration files `private-crypto.properties`, `crypto.properties`, `private-as4.properties` and `as4.properties` are no longer read
* The configuration properties `server.debug`, `server.production`, `server.nostartupinfo`, `server.datapath`, `server.profile`, `server.incoming.duplicatedisposal.minutes` and `server.address` are no longer supported
* Removed all deprecated elements
* Extended the API of `ESimpleUserMessageSendResult`
* Added `AbstractAS4UserMessageBuilder.sendMessageAndCheckForReceipt` overload with an exception consumer (see [issue #48](https://github.com/phax/phase4/pull/48))

v0.14.0 - 2021-01-27
* Changed the default directory structure of the incoming and outgoing dumper as well as the raw response consumer to have subdirectories for year, month and day of month
* Extended `Phase4OutgoingAttachment` to also have a `Charset` parameter. Thanks to [@pavelrotek](https://github.com/pavelrotek) for pointing this out.
* `Phase4OutgoingAttachment` can now work on `byte[]` and `File`.
* Added support for the ENTSOG AS4 profile (see [issue #46](https://github.com/phax/phase4/pull/46)). Therefore the new submodules `phase4-profile-entsog` as well as `phase4-entsog-client` were added. Thanks to [@pavelrotek](https://github.com/pavelrotek) for providing it.
* Removed all elements deprecated in 0.13.x or earlier

v0.13.2 - 2021-01-22
* Fixed an error that an empty `MessageProperties` element is created which would not be XSD compliant. Thanks to Amish Regmi for pointing this out.

v0.13.1 - 2021-01-20
* Updated to WSS4J 2.3.1
* Updated to ph-web 9.5.2 updating the U-NAPTR lookup code for BDXL lookups
* Added new class `EbmsError` to implement `IEbmsError` next to `EEbmsError`
* The `AS4RequestHandler` received a `SoapProcessingFinalizedCallback` to be able to get notified on asynchronous processing finalization
* Extended `IAS4IncomingProfileSelector` to allow to disable the AS4 profile validation of PModes
* Remembering the MessageID earlier in the process, so that error messages can always use the `RefToMessageId` properly
* Fine-tuned the CEF and Peppol PMode checks a bit

v0.13.0 - 2020-12-11
* Extended exception API to that constructors with only another exception are present
* Extended the Peppol demo server to store the attachments by default, even if the payload check does not work
* Updated to peppol-commons 8.3.1 that fixes the Peppol SBDH `TypeVersion` check
* The Peppol client builder no longer sets an invalid default `TypeVersion` in the SBDH
* Added new interface `IAS4SenderInterrupt` to allow all sender builders to interrupt sending at a late stage
* The HTTP retry settings are now assembled in the class `HttpRetrySettings`
* `AbstractAS4Client` is no longer derived from `BasicHttpPoster` but instead has a customizable member that is responsible for the sending. This allows for exchanging the underlying HTTP engine.
* The UserMessage builder now has a simplified `sendMessageAndCheckForReceipt` method that does all the success/error checks internally
* Extended the `AS4ClientSentMessage` to also contain the HTTP response status line and the response HTTP headers
* Added a new interface `IAS4IncomingProfileSelector` to make profile selection customizable
* Renamed interface `IIncomingAttachmentFactory` to `IAS4IncomingAttachmentFactory`
* Added new abstract base class `AbstractAS4RawResponseConsumer` to customize handling of status line and http headers
* `AS4RawResponseConsumerWriteToFile` now logs the status line and the response headers by default (backward incompatible change)
* The default filenames created from `AS4RawResponseConsumerWriteToFile` now use the extension `.as4response` instead of `-response.xml` because they are no longer pure XML
* Moved method `readCryptoPropertiesFromFile` from `AS4CryptoFactoryPropertiesFile` to `AS4CryptoFactoryProperties`

v0.12.6 - 2020-11-25
* Updated from "ph-bdve*" to "phive*" - see https://github.com/phax/phive and https://github.com/phax/phive-rules for details

v0.12.5 - 2020-11-25
* Updated to peppol-commons 8.3.0

v0.12.4 - 2020-11-18
* Remembering the original compression state of incoming attachments
* Updated to ph-bdve-rules 1.0.14 including Peppol Fall 2020 release corrigendum

v0.12.3 - 2020-11-06
* The `phase4-server-webapp` project now also stores all incoming messages to the dump path
* Ensure the incoming dumper `AS4IncomingDumperFileBased` creates a unique filename by default
* Allow an empty AS4 Conversation ID in a UserMessage
* Ensuring that outgoing messages can be dumped, even if retries is set to 0 (see [issue #43](https://github.com/phax/phase4/issues/43))

v0.12.2 - 2020-10-05
* Extended the `IPhase4PeppolIncomingSBDHandlerSPI` interface to be able to reject messages on the AS4 layer
* Updated to ph-bdve-rules 1.0.8

v0.12.1 - 2020-09-28
* Updated to peppol-commons 8.2.4
* Made the value checks when reading Peppol SBDH documents customizable via `Phase4PeppolServletConfiguration.setPerformSBDHValueChecks`
* Extended the Peppol client sender API to easily send special binary and text payload

v0.12.0 - 2020-09-22
* Extended the `IPModeResolver` to also contain the agreementRef value (for ENTSOG) - backwards incompatible change
* Added support for custom "Part properties" in `IAS4Attachment` (for ENTSOG)
* The sending date and time of the AS4 message can now be configured in the client
* Made class `PMode` more static (see [issue #41](https://github.com/phax/phase4/issues/41))
* `PModeValidationException` is now a subclass of `Phase4Exception`
* Added setters to some PMode related domain classes
* A default serialization of the PMode objects as JSON is available (see [issue #40](https://github.com/phax/phase4/issues/40))
* The internal interface `IAS4MessageState` is now standalone
* Made the incoming message metadata in class `AS4XServletHandler` easily customizable.
* Made truststore accessible through `IAS4CryptoFactory`
* Added new interface `IAS4UserMessageConsumer`
* Extended API to make PullRequest sending simpler
* Moved shared fields from `AbstractAS4UserMessageBuilder` to `AbstractAS4MessageBuilder`
* Added new sanity builder for AS4 Pull Requests using `Phase4Sender.builderPullRequest()`
* Changed `PMode IAS4ServletPullRequestProcessorSPI.processAS4UserMessage` to `IPMode IAS4ServletPullRequestProcessorSPI.findPMode`

v0.11.1 - 2020-09-17
* Updated to Jakarta JAXB 2.3.3
* Updated to ph-sbdh 4.1.1
* Updated to peppol-commons 8.2.2

v0.11.0 - 2020-09-08
* Extracted new enum `ECryptoKeyIdentifierType` to make the key information type customizable
* Reworked the configuration so that system properties and environment variables can also be used
* The class `AS4Configuration` is now the primary source for configuration stuff
* Class `AS4ServerConfiguration` was deleted
* Extracted the class `AS4CryptoFactoryProperties` as the base class for `AS4CryptoFactoryPropertiesFile`
* Deprecated class `AS4CryptoFactoryPropertiesFile` in favour of `AS4CryptoFactoryProperties`
* The file `crypto.properties` is considered deprecated. All values should be placed now in `phase4.properties`.
* By default the "in memory" managers are enabled. To disable this, add `phase4.manager.inmemory=false` in your configuration.
* Dumping interfaces no longer implement `Serializable`
* Added missing `onEndRequest` call to the outgoing dumper when sending responses
* v0.10.6 - 2020-09-03
* The CEF client now has support for OASIS BDXR SMP v2
* The signature canonicalization method can now be customized
* Created new submodule `phase4-dynamic-discovery` that contains the shared parts used for dynamic discovery with SML and SMP
* `phase4-peppol-client` and `phase4-cef-client` use the classes from `phase4-dynamic-discovery` - backwards incompatible change

v0.10.5 - 2020-08-30
* Updated to ph-commons 9.4.7
* Updated to ph-oton 8.2.6
* Updated to peppol-commons 8.1.7
* Replaced `AS4WorkerPool` with `PhotonWorkerPool`
* Improved validation of Peppol requirements for incoming messages, if the correct AS4 Profile "peppol" is selected
* Using Java 8 date and time classes for JAXB created classes

v0.10.4 - 2020-07-22
* Extracted `IAS4ProfileManager` interface
* Added profile manager to the `IManagerFactory` interface
* Reworked the WSS4J initialization code to try to avoid the WSS-660 issue

v0.10.3 - 2020-07-15
* Updated to ph-commons 9.4.6
* Added `AS4ServerInitializer.shutdownAS4Server` to gracefully unschedule all jobs
* Improved customizability of the `Phase4CEFSender` to define if the `@type` attribute should be emitted or not
* Fixed an invalid `Content-Type` parsing issue, if an empty parameter is contained

v0.10.2 - 2020-07-07
* Fixed an UnsupportedOperationException when AS4 HTTP Debugging was enabled AND an outgoing dumper was registered (see [issue #39](https://github.com/phax/phase4/issues/39))
* Extended Peppol SBDH based builder to set the identifiers from the SBDH (see [issue #22](https://github.com/phax/phase4/issues/22))
* Moved the `HttpClientFactory` setting one class up from `AbstractAS4UserMessageBuilder` to `AbstractAS4MessageBuilder`
* Improved the configurability of the dumpers   

v0.10.1 - 2020-06-24
* Added the possibility to provide a custom VESRegistry to the Peppol client to provide additional validation rules
* Changed the method `IAS4DuplicateManager` method `findFirst` to `getItemOfMessageID` to be implementable in different ways
* Updated to WSS4J 2.3.0 and XMLSec 2.2.0
* Using `ph-xsds-xlink` and `ph-xsds-xml` for a shared "XLink" JAXB artefact

v0.10.0 - 2020-06-08
* Updated to ph-bdve 6.0.0
* Merged `phase4-servlet` into `phase4-lib`; therefore dropped `phase4-servlet` submodule
* Moved internal classes to new packages: `BasicHttpPoster`, `AS4BidirectionalClientHelper`
* Added a new class `Phase4Sender` that does offer sending capabilities with the builder pattern
* All the client builders were unified - that creates incompatible name changes to `Phase4PeppolSender` (as in `setSenderPartyID` &rarr; `senderPartyID`)
* Extracted `IAS4TimestampManager` to be able to provide custom timestamps 

v0.9.17 - 2020-05-27
* Changed Maven groupId to `com.helger.phase4`
* Updated to ph-commons 9.4.4

v0.9.16 - 2020-05-20
* Becoming more specific in thrown exceptions. Avoiding all "throws Exception"
* Fixed a potential concurrency error in `IPModeManager` implementations when calling "createOrUpdatePMode"
* Fixed a potential concurrency error in `AS4CryptoFactoryPropertiesFile.getDefaultInstance()`
* Added new class `Phase4OutgoingAttachment` for easier creation of outgoing attachments
* Extended the `Phase4CEFSender` to handle multiple attachments. 
* Extended the `Phase4CEFSender` to allow overriding "Action" and "Service" 

v0.9.15 - 2020-05-19
* Increased customizability of `AS4XServletHandler`
* Added a new submodule `phase4-cef-client` for easy sending using the CEF profile
* Note: this version had a problem when deploying to Maven Central - **so it's binary representation is broken**

v0.9.14 - 2020-04-28
* Updated to WSS4J 2.2.5
* Updated to ph-commons 9.4.1
* Improved configurability of `MetaAS4Manager`
* Moved callback interface `IPhase4PeppolResponseConsumer` to `IAS4RawResponseConsumer` in `phase4-lib` 
* Moved callback interface `IPhase4PeppolSignalMessageConsumer` to `IAS4SignalMessageConsumer` in `phase4-lib`
* Moved `Phase4PeppolSender.parseSignalMessage` to class `AS4IncomingHandler` in `phase4-servlet`
* Removed the check for the `refToMessageInError` attribute when receiving "Error SignalMessages"

v0.9.13 - 2020-03-17
* Moved `originalSender` and `finalRecipient` tests to the CEF and Peppol profiles (see [issue #33](https://github.com/phax/phase4/issues/33))
* Added new class `AS4ProfileSelector` for more flexible profile selection
* Added possibility for dumping the created SBDH in `Phase4PeppolSender.Builder` (see [issue #34](https://github.com/phax/phase4/issues/34))
* Made the setter of `Phase4PeppolServletMessageProcessorSPI` chainable
* Extracted class `Phase4PeppolReceiverCheckData` to make the consistency check more flexible.

v0.9.12 - 2020-03-09
* Fixed potential NPE in error case (see [issue #32](https://github.com/phax/phase4/issues/32))
* Fixed the setting of the `originalSender` and the `finalRecipient` message properties for Peppol. The `type` attribute must contain the identifier scheme.

v0.9.11 - 2020-03-03
* Updated to ph-web 9.1.10
* Propagating processing errors to the client (see [issue #30](https://github.com/phax/phase4/issues/30)) - thanks to https://github.com/RovoMe
* Replaced the unchecked `AS4BadRequestException` with the checked `Phase4Exception` (backwards incompatible change)

v0.9.10 - 2020-02-16
* Fixed a stupid error in the demo code that prohibits the correct receiver check activation - see https://github.com/phax/phase4/commit/796c054d972562d31fe33597b8f7938081b8183e for the resolution
* Invoking the `AS4RequestHandler` error consumer also on asynchronous processing
* Extended the error consumer interface of `AS4RequestHandler` from `Consumer` to `IAS4RequestHandlerErrorConsumer` (backwards incompatible change)
* Extended the message metadata class `AS4IncomingMessageMetadata`
* Updated to ph-web 9.1.9

v0.9.9 - 2020-02-09
* Removed the methods deprecated in v0.9.8
* Updated to peppol-commons 8.x
* Extended `Phase4PeppolEndpointDetailProviderSMP` API
* Added new subproject `phase4-peppol-server-webapp` with a demo server for receiving messages via Peppol
* Extended `IAS4IncomingDumper` API with an "end request" notifier
* The asynchronous response now also uses the outgoing dumper
* Merged two methods in class `IAS4ResponseAbstraction` into one (backwards incompatible change)
* Invoking the outgoing dumper also for responses sent for incoming messages

v0.9.8 - 2020-01-29
* Added possibility to use external message ID in Peppol client
* Added new classes `AS4IncomingDumperSingleUse` and `AS4OutgoingDumperSingleUse` for easier per-call dumping
* Peppol client now has an additional callback to retrieve the AS4 URL where the message is send to
* No longer throwing an exception if `phase4.properties` is not available. Changed to a warning.
* Added new class `AS4IncomingMessageMetadata` to hold metadata for each incoming message
* The `IAS4ServletMessageProcessorSPI` API was modified to now include `IAS4IncomingMessageMetadata` (backwards incompatible change)  
* The `IPhase4PeppolIncomingSBDHandlerSPI` API was modified to now include `IAS4IncomingMessageMetadata` as well as `PeppolSBDHDocument`, `Ebms3UserMessage` and `IAS4MessageState` (backwards incompatible change)  
* The `IAS4IncomingDumper` API was modified to now include `IAS4IncomingMessageMetadata` (backwards incompatible change)  
* Added the original (potentially encrypted) SOAP document into `IAS4MessageState`
* Renamed type `ESOAPVersion` to `ESoapVersion` (backwards incompatible change)
* Method names in `IAS4ClientBuildMessageCallback` changed to use `Soap` instead of `SOAP`
* Extended `IAS4ServletMessageProcessorSPI` with a possibility to process the response message send out
* Renamed `AS4CryptoFactory` to `AS4CryptoFactoryPropertiesFile` (backwards incompatible change)

v0.9.7 - 2020-01-20
* Removed the default configuration files from `phase4-peppol-client`
* Added the new submodule `phase4-peppol-servlet` with the Peppol specific receiving stuff
* Extracted interface `IAS4Attachment` from `WSS4JAttachment` for read-only access
* Fixed NPE when receiving an attachment without a "Content-ID"
* Removed all deprecated and unused methods from previous versions
* Extracted `IAS4CryptoFactory` interface for broader usage
* Added possibility to use a preconfigured receiver AP certificate and endpoint URL for the Peppol client
* Changed `IPhase4PeppolValidatonResultHandler` to be an empty interface and `Phase4PeppolValidatonResultHandler` is the default implementation
* The base class of `Phase4PeppolException` changed from `Exception` to `Phase4Exception`
* Incoming messages are checked via against the values configured in class `Phase4PeppolServletConfiguration`
* For security reasons the dependency to the XML pull parser "woodstox" was removed
* For security reasons the dependency to the DNS library "dnsjava" was removed
* Added the new class `AS4CryptoFactoryInMemoryKeyStore` that takes an in-memory key store and trust store (see [issue #28](https://github.com/phax/phase4/issues/28))
* Updated to peppol-commons 7.0.6 with more flexible SMP client API
* `SOAPHeaderElementProcessorRegistry` is no longer a singleton
* The Peppol client can now handle Receipts that are MIME encoded
* The Peppol client now verifies the signatures of the response messages
* The Peppol client now honours the "incoming dumper" for the response messages

v0.9.6 - 2019-12-12
* Removed the "ExceptionCallback" from `Phase4PeppolSender`
* Changed the data types of "ResponseConsumer" and "SignalMsgConsumer" from `Phase4PeppolSender` to be able to throw exception (binary incompatible change)
* Added the possibility to configure the keystore without the need of having the `crypto.properties` file
* Extracted interface `IMPCManager` from `MPCManager` and using it internally
* Extracted interface `IPModeManager` from `PModeManager` and using it internally
* The method `IPModeManager.validatePMode` now throws a checked `PModeValidationException` exception (incompatible change)
* Added the possibility to customize the outgoing dumper in class `Phase4PeppolSender`
* Added specific `Phase4PeppolSMPException` for SMP lookup errors (incompatible change)
* Extracted interface `IAS4DuplicateManager` from `AS4DuplicateManager` and using it internally
* Added the possibility to send pre-build SBDH messages (see [issue #22](https://github.com/phax/phase4/issues/22)) (binary incompatible change)
* Added support for creating in-memory managers only, using the system property `phase4.manager.inmemory`
* Parameter type of `IAS4IncomingDumper.onNewRequest` changed to `HttpHeaderMap` (incompatible change)
* Made `AS4RequestHandler` usage more flexible to not solely rely on the Servlet API
* New logo thanks to Maria Petritsopoulou - http://stirringpixels.com/

v0.9.5 - 2019-11-27
* Enforcing the usage of `Phase4PeppolSender.builder()` by making the main sending method private
* Updated to peppol-commons 7.0.4 (moved classes `PeppolCerticateChecker` and `EPeppolCertificateCheckResult` there) (incompatible change)
* Replaced the Peppol client "certificate consumer" type to be `IPhase4PeppolCertificateCheckResultHandler` (incompatible change)

v0.9.4 - 2019-11-20
* Updated to ph-commons 9.3.8
* Added OCSP/CLR check for Peppol certificates
* Added support for validation of outgoing Peppol messages using the default Peppol Schematrons
* Extended the Peppol client API a bit for client side validation (see [issue #19](https://github.com/phax/phase4/issues/19))
* Outgoing messages now have the User-Agent HTTP header set (see [issue #20](https://github.com/phax/phase4/issues/20))
* Fixed a typo in the short name of `EBMS_FAILED_DECRYPTION` (see [issue #21](https://github.com/phax/phase4/issues/21))
* Added a new `Builder` class for the Peppol AS4 client - use `Phase4PeppolSender.builder()` to get started

v0.9.3 - 2019-11-05
* Updated to peppol-commons 7.0.3
* Added new subproject `phase4-peppol-client` to easily send AS4 messages to Peppol
* Fixed default initiator URL (see [issue #18](https://github.com/phax/phase4/issues/18))

v0.9.2 - 2019-10-07
* Fixed an invalid assumption in the Peppol PMode validator.

v0.9.1 - 2019-09-06 - Peppol conformant
* Ignored WSS4J dependency "ehcache" to create smaller deployments
* Added new subproject `phase4-profile-peppol` for the Peppol AS4 profile
* From Party ID type and To Party ID type can now be set in the client
* The service type can now be set in a PMode
* Requires ph-commons 9.3.6
* Requires ph-web 9.1.3
* This is the first version passing the Peppol Testbed v1

v0.9.0 - 2019-08-08 - CEF conformant
* The GitHub repository was officially renamed to **phase4**
* All Maven artifact IDs were renamed from `ph-as4-*` to `phase4-*`
* The package names changes from `com.helger.as4.*` to `com.helger.phase4.*`
* Updated to WSS4J 2.2.4
* Updated to ph-oton 8.2.0
* Updated to peppol-commons 7.0.0
* Updated to ph-commons 9.3.5
* The submodule `ph-as4-esens` was renamed to `phase4-profile-cef`
* The AS4 message handler now have a chance to access the received HTTP headers
* Renamed `ph-as4-server-webapp-test` to `phase4-test`
* Improved Crypto stuff configurability
* Renamed `AS4ResourceManager` to `AS4ResourceHelper`
* Renamed `AS4Handler` to `AS4RequestHandler`
* Reworked client API so that it can be used chainable
* Added retry support to clients
* Added possibility to dump incoming and outgoing requests using `AS4DumpManager`
* This version passes the CEF "AS4 Basic Connectivity Tests"
* This version passes the CEF "AS4 Common Profile Test Assertions"
* This version passes the CEF "AS4 Four Corner Profile Enhancement Test Assertions" 

v0.8.2 - 2019-02-27
* Adoptions for integration into TOOP

v0.8.1 - 2018-11-26
* The web application now uses LOG4J 2.x
* Requires at least ph-commons 9.2.0
* Added `@type`-fix from https://issues.oasis-open.org/projects/EBXMLMSG/issues/EBXMLMSG-2

v0.8.0 - 2018-06-21
* Updated to ph-commons 9.1.2
* Updated to BouncyCastle 1.59
* Updated to WSS4J 2.2.2
* Successfully send test messages to AS4.NET and Holodeck 3.x

v0.7.0 - 2017-07-24
* Added HTTP retry for client
* Added server duplicate message detection for incoming messages
* `MessageInfo/Timestamp` uses UTC - thanks Sander
* Added two-way handling
* Fixed bug that Receipt is not signed (if desired)
* Removed `PModeConfig` in favor of redundant `PMode` objects
* Removed partner handling - not needed anymore 
* To be on the safe side, delete all previously created `as4-*.xml` files as there were incompatible changes.
* Added a second webapp - one for demo, one for testing

v0.6.0 - 2017-01-26
* Extracted subproject `ph-as4-servlet` with only the AS4Servlet
* Unified the namespaces across the sub-projects
* Requires ph-web 8.7.2 or higher
* Renamed `ph-as4-server` to `ph-as4-server-webapp-demo`

v0.5.0 - 2017-01-18
* Initial release
* Has everything needs for sending and receiving using the eSENS P-Mode profiles
* Basic compatibility with Holodeck 2.1.2 is provided
* Supports signed messages
* Supports encrypted messages
* Supports compressed messages
* Targets to be easily integrateable into existing solutions
* Requires Java 8 for building and execution
