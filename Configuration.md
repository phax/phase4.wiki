The primary configuration file for phase4 is called `application.properties` (the legacy name `phase4.properties` is no longer supported since phase4 v5.0.0).
Up to and including v4.x, settings in `phase4.properties` have higher precedence, but `application.properties` has smarter ways to resolve it and is therefore preferred.

It contains both the phase4 specific configuration items as well as the WSS4J ones (see https://ws.apache.org/wss4j/config.html).
The resolution of the configuration properties is not bound to the configuration file - system properties and environment variables can also be used.
See https://github.com/phax/ph-commons/wiki/ph-config for details.
Upon resolution of configuration values
* Java system properties have the highest priority (400)
* before environment variables (300)
* the file `private-phase4.properties` (204) (**deprecated**, removed in v5.0.0)
* the file `phase4.properties` (203) (**deprecated**, removed in v5.0.0)
* the file `private-application.json` (195)
* the file `private-application.properties` (190)*
* the file `application.json` (185)
* the file `application.properties` (180) 
* and finally the file `reference.properties` (1).

Note: programmatic access to the configuration is solely achieved via class `com.helger.phase4.config.AS4Configuration`.

## WSS4J properties

Note: the descriptions and the default values are taken from [WSS4J](https://ws.apache.org/wss4j/config.html).

* **`org.apache.wss4j.crypto.provider`** (unused since v3.0.0): WSS4J specific provider used to create Crypto instances. Defaults to `org.apache.wss4j.common.crypto.Merlin`.
* **`org.apache.wss4j.crypto.merlin.keystore.type`**: the keystore type. Usually one of `JKS` or `PKCS12`. Defaults to `PKCS12` (since v5.0.0; before it was `JKS`).
* **`org.apache.wss4j.crypto.merlin.keystore.file`**: the path to the keystore. Can be an entry in the class path, a URL or an absolute file path.
* **`org.apache.wss4j.crypto.merlin.keystore.password`**: the password to the whole keystore.
* **`org.apache.wss4j.crypto.merlin.keystore.alias`**: the alias of the key to be used inside the keystore. **Hint** case sensitivity may be important here.
* **`org.apache.wss4j.crypto.merlin.keystore.private.password`**: the password to access the key only. May be different from the keystore password.

* **`org.apache.wss4j.crypto.merlin.load.cacerts`** (unused since v3.0.0): Whether or not to load the CA certificates in `${java.home}/lib/security/cacerts` (default is `false`).
* **`org.apache.wss4j.crypto.merlin.truststore.provider`** (unused since v3.0.0): The provider used to load truststores. By default it’s the same as the keystore provider. Set to an empty value to force use of the JRE’s default provider.
* **`org.apache.wss4j.crypto.merlin.truststore.type`**: The truststore type. Usually one of `JKS` or `PKCS12`. Defaults to `PKCS12` (since v5.0.0; before it was `JKS`).
* **`org.apache.wss4j.crypto.merlin.truststore.file`**: The location of the truststore. Can be an entry in the class path, a URL or an absolute file path.
* **`org.apache.wss4j.crypto.merlin.truststore.password`**: The truststore password. Defaults to `changeit`.

Note: for Peppol users the key store must contain the AccessPoint private key and the truststore must contain the Peppol truststore.

### Multi profile key store and trust store configuration

This works with version 3.0.0-beta2 and onwards only.

Multiple key stores may be configured below a selectable configuration prefix (the below example uses 'dummy'), followed by constant sub-properties:
* **`dummy.keystore.type`**: the keystore type. Usually one of `JKS` or `PKCS12`.
* **`dummy.keystore.file`**: the path to the keystore. Can be an entry in the class path, a URL or an absolute file path.
* **`dummy.keystore.password`**: the password to the whole keystore.
* **`dummy.keystore.alias`**: the alias of the key to be used inside the keystore. **Hint** case sensitivity may be important here.
* **`dummy.keystore.private.password`**: the password to access the key only. May be different from the keystore password.

Multiple trust stores may be configured below a selectable configuration prefix (the below example uses 'dummy'), followed by constant sub-properties:
* **`dummy.truststore.type`**: The truststore type. Usually one of `JKS` or `PKCS12`.
* **`dummy.truststore.file`**: The location of the truststore. Can be an entry in the class path, a URL or an absolute file path.
* **`dummy.truststore.password`**: The truststore password.

Note: For the default key store and trust store, the configuration prefix is automatically `org.apache.wss4j.crypto.merlin`

Note: To use multiple key stores and trust stores, you need to provide the respective configuration prefix to the constructor of `AS4CryptoFactoryConfiguration`

## phase4 properties

The properties have the following meaning
* **`global.debug`**: enable or disable the global debugging mode in the system. It is recommended to have this always set to `false` except you are developing with the components. Valid values are `true` and `false`.
* **`global.production`**: enable or disable the global production mode in the system. It is recommended to have this set to `true` when running an instance in a production like environment to improve performance and limit internal checks. Valid values are `true` and `false`.
* **`global.nostartupinfo`**: disable the logging of certain internals upon server startup when set to `true`. Valid values are `true` and `false`.
* **`global.datapath`**: the writable directory where the server stores data. It is recommended to be an absolute path (starting with `/`). The default value is the relative directory `conf`.

* **`phase4.manager.inmemory`**: if this property is set to `true` than phase4 will not create persistent data for PModes ands other domain objects. The default value is `true`.
* **`phase4.wss4j.syncsecurity`**: if this property is set to `true` all signing, encryption, signature verification and decryption is linearized in an artificial lock. This should help working around the https://issues.apache.org/jira/browse/WSS-660 bug if one Java runtime needs to contain multiple instances of phase4. Note: this flag is still experimental. Note: this is only a work-around if only phase4 based applications run in the same Java runtime - if other WSS4J applications (like e.g. Oxalis) are also run, this switch does not solve the issue. Defaults to `false`.
* **`phase4.default.profile`** (before 3.0.0-beta2: **`phase4.profile`**): a specific AS4 profile ID to be used, if none was configured. This property should not be set in a multi-profile environment to avoid unwanted side effects.
* **`phase4.incoming.duplicatedisposal.minutes`**: the number of minutes a message is kept for duplication check. After that time, the same message can be retrieved again. Valid values are integer numbers &ge; 0. The default value is `10`.
* **`phase4.incoming.duplicate.handling`**: defines how an incoming duplicate message (same Message ID) is handled. Valid values are:
    * `error`: the ebMS Error `EBMS:4001` is returned to the sender and the SPIs are not invoked. This is the default.
    * `dismiss`: the duplicate is silently dismissed, meaning the SPIs are not invoked and the usual Receipt is returned.
    * `process`: the duplicate is processed again like a new message, meaning the SPIs are invoked and the usual Receipt is returned. The SPIs can detect the duplicate via `IAS4IncomingMessageState.isDuplicate()`.

  An invalid value is logged and the default is used. The handling can also be set per `AS4RequestHandler` via `setIncomingDuplicateHandling(EAS4IncomingDuplicateHandling)`. It does not apply if the PMode disables duplicate detection. Since v5.0.0.
* **`phase4.incoming.duplicate.returnerror`** (deprecated since v5.0.0): the legacy boolean predecessor of `phase4.incoming.duplicate.handling`. It is only evaluated if `phase4.incoming.duplicate.handling` is not configured: `true` means `error`, `false` means `dismiss`. If it is used, a warning is logged once. Since v4.8.1.
* **`phase4.dump.path`**: the base path where dumps of incoming and outgoing files should be created, if the respective dumpers are activated. The default value is `phase4-dumps` relative to the current working directory.
* **`phase4.endpoint.address`**: the public URL of this AS4 server to send responses to. This value is optional. This value is checked by the underlying profile.
    * In the case of Peppol and CEF, this value needs to have the `https` protocol (except the global debug mode is enabled in which case the `http` protocol is also allowed)
    * In the case of ENTSOG this value needs to be `http` or `https`
* **`phase4.errormsg.include.stacktraces`** (since v2.7.5): by setting this value to `true` stack traces will be included in AS4 Error Messages. The default is `false` (since v3.0.2). 
* **`phase4.compatibility.domibus`** (since v4.0.1): by setting this value to `true`, the compatibility to Domibus is increased. This specifically focuses on the formatting of fractional seconds in the `MessageInfo/Timestamp` element.
* **`phase4.http.response.accept.allstatuscodes`** (since v4.1.1, removed in v5.0.0): this property was removed in v5.0.0 - all HTTP status codes are always processed. Before, setting it to `false` meant that phase4 only processed HTTP responses with an HTTP status code of 2xx.
* **`phase4.incoming.mime.maxpartheadersize.bytes`** (since v4.6.0): the maximum size of the header section of a single MIME part of an incoming multipart message, in bytes. Parts with larger header sections are rejected to protect against unbounded memory consumption. The default value is `65536` (64 KB). Configured values below the minimum of `1024` (1 KB) are ignored with a warning, and the default value is used instead.
* **`phase4.incoming.maxmessagesize.bytes`** (since v4.6.0): the maximum size of a single incoming message, in bytes. Larger messages are rejected with HTTP status code 400. The default value is `1073741824` (1 GB). A value &lt; 0 disables the check.
* **`phase4.incoming.maxattachmentcount`** (since v4.6.0): the maximum number of attachments of a single incoming message. Messages with more attachments are rejected with HTTP status code 400. The default value is `100`. A value &lt; 0 disables the check.
* **`phase4.incoming.attachment.maxsize.bytes`** (since v4.6.0): the maximum size of a single incoming attachment, in bytes, as it is received (so still compressed and/or encrypted). The default value is `1073741824` (1 GB). A value &lt; 0 disables the check.
* **`phase4.incoming.attachment.maxdecompressedsize.bytes`** (since v4.6.0): the maximum size of the decompressed content of a single incoming attachment, in bytes. Exceeding this limit leads to the AS4 error `EBMS:0303` (Decompression Failure) in the message processors of the Peppol, DBNAlliance and HR eDelivery profiles. The default value is `1073741824` (1 GB). A value &lt; 0 disables the check.
* **`phase4.incoming.attachment.maxcompressionratio`** (since v4.6.0): the maximum ratio of decompressed to compressed bytes of a single incoming attachment. This is the effective protection against "decompression bombs", because it takes effect long before the absolute size limit is reached. The first 1 MB of decompressed content is always accepted, to avoid false positives caused by the read ahead buffering of the decompressing stream. Exceeding this limit is handled like the previous property. The default value is `1000`. A value &lt; 0 disables the check.
* **`phase4.incoming.signature.requirefullcoverage`** (since v4.6.0): if this property is set to `true`, the signature of an incoming message must cover all message parts required by the AS4 profile in use (see `IAS4ProfileValidator.getRequiredSignedParts(boolean)`, since v4.6.1). By default that is the ebMS `Messaging` header element and all attachments; for messages without attachments the SOAP `Body` element must be covered as well - for messages with attachments it must not, because the AS4 profile chapter 5.1.5 only demands the `eb:Messaging` header element and all MIME body parts. Messages with an incomplete signature coverage are rejected with the AS4 error `EBMS:0103` (Policy Noncompliance). This is the protection against XML signature wrapping attacks. Setting this to `false` only logs a warning and processes the message anyway. The default value is `true`.
* **`phase4.incoming.security.enforcepmode`** (since v4.8.0): if this property is set to `true`, the security settings of the effective PMode leg are enforced on incoming UserMessages. If the PMode leg defines a signature algorithm, the message must be signed, and if it defines an encryption algorithm, the message must be encrypted. Messages that do not meet these requirements are rejected with the AS4 error `EBMS:0103` (Policy Noncompliance) before any message processor SPI is invoked. Signal messages (Receipts, Errors) and PullRequests are not affected. The default value is `true` (since v5.0.0; before it was `false`).
* **`phase4.incoming.strict.messageids`** (since v4.8.4): if this property is set to `true`, a pushed incoming UserMessage on leg 1 whose `eb:MessageId` is not a valid RFC 2822 `msg-id` value (`id-left@id-right` without angle brackets, as required by ebMS 3.0 Core section 5.2.2.1) is rejected with the AS4 error `EBMS:0009`. If this property is `false`, only a warning is logged. All other incoming cases always lead to a warning only, and the message IDs of outgoing messages are always checked. The default value is `true`.
* **`phase4.outgoing.strict.receiptnrr`** (since v5.0.0): if this property is set to `true`, a received AS4 Receipt whose NRR (`NonRepudiationInformation`) does not match the DSig references of the sent UserMessage (missing, additional, duplicate or changed references) lets `sendMessageAndCheckForReceipt` fail with `EAS4UserMessageSendResult.INVALID_SIGNAL_MESSAGE_RECEIVED`. If this property is `false`, the mismatch is only passed to the `IAS4SignalMessageValidationResultHandler` (which logs it by default) and the Receipt is accepted. Receipts without NRR are not affected. The value can be overridden per message via the builder method `strictReceiptNrr(boolean)`. The default value is `true` (before v5.0.0 the mismatch was only logged).
* **`phase4.outgoing.response.maxsize.bytes`** (since v5.0.0): the maximum size of the HTTP response to an outgoing message, in bytes, if phase4 reads the response into memory (e.g. a Receipt, an Error or a SOAP Fault). A larger response is rejected with an `AS4HttpResponseTooLargeException` and the message is not resent, because the peer would send the same response again. Before v5.0.0 there was no limit. The default value is `104857600` (100 MB). A value &lt; 0 disables the check.

## Peppol properties

These properties are only evaluated by the Peppol modules. Since v5.0.0 their names and default values are available as constants in `AS4PeppolConfiguration` (`phase4-profile-peppol`).

* **`phase4.peppol.inbound.reject-on-non-compliance`**: if this property is `true`, an incoming Peppol message that violates the Peppol AS4 profile (e.g. certificate references, message properties, PartyIds, Service and Action) is rejected with an AS4 error. If it is `false`, the violation is only logged. See [[AS4 Errors]] for the affected checks. The default value is `true`.
* **`phase4.peppol.inbound.check-seat-id`** (since v4.8.2): if this property is `true`, the `PartyId` values of incoming Peppol messages must match the Peppol seat ID pattern. Set it to `false` for networks that use the Peppol rules with other PartyIds (e.g. Nemhandel). The default value is `true`.
