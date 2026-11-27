The DBNAlliance AS4 profile is the successor of BPC and independent from CEF and Peppol.

Underlying specification can be obtained from the Digital Business Networks Alliance.

## Profiles

This submodule comes with one profile only:
* ID `dbnalliance` (since v2.7.0) - "DBN Alliance"

## Maven Coordinates

phase4 profile:
```xml
    <dependency>
      <groupId>com.helger.phase4</groupId>
      <artifactId>phase4-profile-dbnalliance</artifactId>
      <version>x.y.z</version>
    </dependency>
```

phase4 client (since v2.7.7):
```xml
    <dependency>
      <groupId>com.helger.phase4</groupId>
      <artifactId>phase4-dbnalliance-client</artifactId>
      <version>x.y.z</version>
    </dependency>
```

phase4 servlet (since v3.1.0):
```xml
    <dependency>
      <groupId>com.helger.phase4</groupId>
      <artifactId>phase4-dbnalliance-servlet</artifactId>
      <version>x.y.z</version>
    </dependency>
```

Register the Servlet `com.helger.phase4.dbnalliance.servlet.Phase4DBNAllianceAS4Servlet` (since v5.0.0) in your application. It only accepts signatures that are based on a certificate (via `AS4CertificateOnlySignatureTrustValidator`).
Then implement the SPI interface `com.helger.phase4.dbnalliance.servlet.IPhase4DBNAllianceIncomingXHEHandlerSPI` to handle incoming DBNAlliance messages.
  Since v5.0.0 the payload is passed to the handler as a stream - see [[Incoming Payload Streaming]] on how to read it.

Since v3.1.0 also an example Server component is available in submodule `phase4-dbnalliance-server-webapp`.
It contains most of the boilerplate code that you need to run the respective server.
