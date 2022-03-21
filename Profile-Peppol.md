phase4 was originally developed for usage in the [Peppol](https://www.peppol.eu) eDelivery network.

Underlying specification: https://docs.peppol.eu/edelivery/as4/specification/ for the full specification

This solution is Peppol compliant since 2019. See the test report at https://github.com/phax/phase4/blob/master/docs/Peppol/TestBedReport-POP000306-20190906T103327.pdf

## AS4 Profiles

This submodule comes with one profile only:
* ID `peppol`

## Peppol Prerequisites

To perform testing with Peppol you **MUST** have a valid Peppol certificate.
Testing with a self-signed certificate does **not** work.
Only certificates that are based on the Peppol AP PKI will be accepted.
You may read https://peppol.helger.com/public/locale-en_US/menuitem-docs-peppol-pki for more information on the Peppol PKI.
To retrieve a Peppol certificate, you must be a member of OpenPeppol AISBL - see https://peppol.eu/get-involved/join-openpeppol/ for details.

## Peppol AS4 specifics

OASIS AS4 is a profile of OASIS EBMS v3. CEF AS4 is a profile of OASIS AS4. Peppol AS4 is a profile of CEF AS4. Find the Peppol specification document at https://docs.peppol.eu/edelivery/as4/specification/

Peppol has a very limited use of AS4. Some highlights are:
* It uses only one-way push
* TLS certificates must have SSL labs test grade "A" - that means e.g. no TLS 1.0 or 1.1 support
* Signing and encryption rules follow the CEF AS4 profile requirements (AES 128 CGM, SHA-256)
* It allows only for one payload
* You have to use MIME encoding for the payload - and are not allowed to add it into the SOAP body
* The payload is always an SBD envelope (Standard Business Document; mostly wrongly addressed as SBDH - Standard Business Document Header) - same as for Peppol AS2
* Compression must be supported but can be chosen on the senders discretion

## Maven Coordinates

```xml
    <dependency>
      <groupId>com.helger.phase4</groupId>
      <artifactId>phase4-profile-peppol</artifactId>
      <version>x.y.z</version>
    </dependency>
```

## Subproject phase4-peppol-client

This subproject is your entry point for **sending** messages into the Peppol eDelivery network.

The contained project contains a class called `Phase4PeppolSender.Builder` (accessible via factory method `Phase4PeppolSender.builder()`) - it contains all the parameters with some example values so that you can start easily. Alternatively the class `Phase4PeppolSender.SBDHBuilder` (accessible via factory method `Phase4PeppolSender.sbdhBuilder()`) offers a build class where you can add your pre-build StandardBusinessDocument, which implies that no implicit validation of the business document takes place. This class contains utility methods to explicitly validate the payload.

As a prerequisite, the file `phase4.properties` must be filled out correctly and your Peppol AP certificate must be provided (the default configured name is `test-ap.p12`).

See the folder https://github.com/phax/phase4/tree/master/phase4-peppol-client/src/test/java/com/helger/phase4/peppol for different examples on how to send messages via the Peppol AS4 client.

The client side validation of outgoing business documents is implemented using [PHIVE](https://github.com/phax/phive) (Philip Helger Integrative Validation Engine).

## Subproject phase4-peppol-servlet

This subproject is your entry point for **receiving** messages from the Peppol eDelivery network using the well known Servlet technology.

It assumes you are running an Application server like [Apache Tomcat](https://tomcat.apache.org/) or [Eclipse Jetty](https://www.eclipse.org/jetty/) to handle incoming connections. Integrations into other application servers like vertx or even the deployment as an AWS Lambda is possible but needs a bit more handcrafting.

Register the Servlet `com.helger.phase4.peppol.servlet.Phase4PeppolServlet` in your application.
Then implement the SPI interface `com.helger.phase4.peppol.servlet.IPhase4PeppolIncomingSBDHandlerSPI` to handle incoming Peppol messages. See [Introduction to the Service Providers Interface](https://docs.oracle.com/javase/tutorial/sound/SPI-intro.html) if you are not familiar with the Java concept of SPI.

Sample setup for `WEB-INF/web.xml`:

```xml
<servlet>
  <servlet-name>Phase4PeppolServlet</servlet-name>
  <servlet-class>com.helger.phase4.peppol.servlet.Phase4PeppolServlet</servlet-class>
</servlet>
<servlet-mapping>
  <servlet-name>Phase4PeppolServlet</servlet-name>
  <url-pattern>/as4</url-pattern>
</servlet-mapping>
```

By default the "receiver checks" are enabled. They are checking if an incoming message is targeted for the correct Access Point and if not will reject the message. That is done by performing an SMP lookup on the receiver/document type/process ID and check if the resulting values match the preconfigured values. That of course requires that the preconfigured values need to be set, before a message can be received. That needs to be done via the static methods in class `Phase4PeppolServletConfiguration`. Alternatively you can disable the receiver checks using the `setReceiverCheckEnabled` method in said class.

Additionally before you can start, an `IAS4CryptoFactory` MUST be set. An implementation of this interface provides the keystore as well as the private key for doing signing and/or encryption services in phase4. Default implementations shipping with phase4 are `AS4CryptoFactoryProperties` and `AS4CryptoFactoryInMemoryKeyStore`. To change that configuration use the extended constructor of `AS4XServletHandler` that itself is instantiated in the `Phase4PeppolServlet` - therefore a custom Servlet class is required, where `Phase4PeppolServlet` should be used as the "copy-paste template" (and don't forget to reference the new servlet class from the `WEB-INF/web.xml` mentioned above). 

## Subproject phase4-peppol-server-webapp

This subproject shows how to a simple standalone Peppol AS4 server could look like.
It is a **demo** implementation and does not do anything with the payload except storing it on disk.
Use this as the basis for implementing your own solution - don't take it "as is".
It takes incoming requests via HTTP POST at the URL `/as4`.

Upon startup it checks that a valid Peppol Access Point (AP) certificate is installed.

It stores all incoming requests on disk based on the incoming date time.
* The full incoming message is stored with extension `.as4in`
* The SOAP document is stored with extension `.soap`
* The (decrypted) Peppol payload (SBD Document) is stored with extension `.sbd`
* The returned receipt is stored with extension `.response`

To configure your certificate, modify the file `phase4.properties`. Usually there is no need to alter the truststore - it's the Peppol default truststore and considered to be constant.

Note: this application uses the property `smp.url` in configuration file `phase4.properties` to locate it's home SMP for cross checking if the incoming request is targeted for itself.

To start it from within your IDE you may run the test class `com.helger.phase4.peppol.server.standalone.RunInJettyPHASE4PEPPOL` - it will spawn on http://localhost:8080`.
For IntelliJ users: make sure the folder `phase4-peppol-server-webapp` is the startup directory.

