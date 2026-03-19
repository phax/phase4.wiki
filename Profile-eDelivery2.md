The eDelivery AS4 2.0 profile implements the EC eDelivery AS4 specification version 2.0 (published December 2024), which obsoletes the previous v1.15 specification.

Underlying specification: https://ec.europa.eu/digital-building-blocks/sites/spaces/DIGITAL/pages/845480153/eDelivery+AS4+-+2.0

**Important:** This specification is **not backward compatible** with previous versions as it uses fundamentally different security algorithms (Ed25519/X25519 instead of RSA).

## Key Changes from AS4 1.x

* **Signing**: Ed25519 (EdDSA) instead of RSA-SHA256
* **Encryption**: AES-128-GCM with X25519 key agreement + HKDF key derivation + AES-128 key wrap (instead of RSA-OAEP key transport)
* **TLS**: Minimum TLS 1.2 required, TLS 1.3 recommended
* **Receipts**: Synchronous only (no async receipts)
* **Payloads**: All payloads in MIME parts only (empty SOAP Body)
* **Username Tokens**: Not supported
* **MEP**: One-Way/Push and Two-Way/Push-and-Push required

## Profiles

This submodule comes with four different profiles:

### Common Usage Profile (EdDSA/X25519)
* Profile ID `edelivery2-eddsa`: expects the "four corner model" with the mandatory message properties `originalSender` and `finalRecipient`
* Profile ID `edelivery2-eddsa-two-corner`: expects the "two corner model" without these message properties

### Alternative Elliptic Curve Profile (ECDSA/ECDH-ES)
* Profile ID `edelivery2-ecdsa`: expects the "four corner model" - allows ECDSA (secp256r1) signing with ECDH-ES key agreement
* Profile ID `edelivery2-ecdsa-two-corner`: expects the "two corner model" with ECDSA

## Security Algorithms

| Aspect | Common Usage Profile | Alternative EC Profile |
|--------|---------------------|----------------------|
| Signing | Ed25519 | ECDSA-SHA256 (secp256r1) |
| Hash | SHA-256 | SHA-256 |
| Encryption | AES-128-GCM | AES-128-GCM |
| Key Agreement | X25519 | ECDH-ES |
| Key Derivation | HKDF (HMAC-SHA256) | HKDF (HMAC-SHA256) |
| Key Wrap | AES-128 KeyWrap | AES-128 KeyWrap |

## Maven Coordinates

For the profile definition:
```xml
    <dependency>
      <groupId>com.helger.phase4</groupId>
      <artifactId>phase4-profile-edelivery2</artifactId>
      <version>x.y.z</version>
    </dependency>
```

For the client (sending messages):
```xml
    <dependency>
      <groupId>com.helger.phase4</groupId>
      <artifactId>phase4-edelivery2-client</artifactId>
      <version>x.y.z</version>
    </dependency>
```

## Sending Example (EdDSA/X25519)

```java
// Load keystore with Ed25519 signing key and X25519 encryption key
final IAS4CryptoFactory aCryptoFactory = new AS4CryptoFactoryInMemoryKeyStore (
    aKeyStore, "sign-alias", "password".toCharArray (), aTrustStore);

// Extract receiver's X25519 encryption certificate
final X509Certificate aReceiverEncCert = ...;

final EAS4UserMessageSendResult eResult =
    Phase4EDelivery2Sender.builderEdDSA ()
        .cryptoFactory (aCryptoFactory)
        .senderParticipantID (IF.createParticipantIdentifier (sType, sSenderID))
        .receiverParticipantID (IF.createParticipantIdentifier (sType, sReceiverID))
        .fromPartyIDType (sPartyIDType)
        .fromPartyID (sFromParty)
        .toPartyIDType (sPartyIDType)
        .toPartyID (sToParty)
        .service (sServiceURL)
        .action (sActionURL)
        .payload (AS4OutgoingAttachment.builder ().data (aPayloadBytes).mimeTypeXML ())
        .receiverEndpointDetails (aReceiverEncCert, sEndpointURL)
        .sendMessageAndCheckForReceipt ();
```

For the ECDSA alternative profile, use `Phase4EDelivery2Sender.builderECDSA()` instead.

## Testing with the EC Security Validator

The EC provides a lightweight security validator for testing AS4 2.0 implementations:
https://ec.europa.eu/digital-building-blocks/code/projects/EDELIVERY/repos/edelivery2-as4-security-validator/browse

See `MainPhase4EDelivery2SendToValidator` in the `phase4-edelivery2-client` test sources for a working example.
