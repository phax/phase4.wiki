This page encapsulates the most relevant aspects on development with phase4

## Submodules

phase4 currently consists of the following submodules:

* **phase4-bom** (since v4.9.1) - Bill of Materials (BOM) containing all phase4 library artefacts
* **phase4-lib** - basic data structures for AS4 handling, sending and receiving
* **phase4-profile-...** - AS4 profile for `...` as well as the PMode and the respective validation
* **phase4-test** - integration test project
* **phase4-server-webapp** - Standalone AS4 server for **demo** purposes
* **phase4-dynamic-discovery** - a shared library that contains common stuff for dynamic discovery using SML and SMP
* **phase4-...-client** - a specific client to send messages using the `...` profile
* **phase4-peppol-servlet** - a specific servlet that can be used to receive messages from Peppol
* **phase4-peppol-server-webapp** - a simple standalone Peppol AS4 server for **demo** purposes

## Usage with Maven

If you want to use phase4 with Maven I suggest the following way:

1. add the BOM into your `<dependencyManagement>` section and
2. add the main artefacts without version in the `<dependency>` block to have a consistent versioning:

Since v4.9.1 the dedicated artefact `phase4-bom` should be used as the BOM.
It only contains the phase4 artefacts and no third-party dependency management.
For older versions, use `phase4-parent-pom` instead.

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/maven-v4_0_0.xsd">
...
  <dependencyManagement>
    <dependencies>
...
      <!-- step 1 -->
      <dependency>
        <groupId>com.helger.phase4</groupId>
        <artifactId>phase4-bom</artifactId>
        <version>x.y.z</version>
        <type>pom</type>
        <scope>import</scope>
      </dependency>
...
    </dependencies>
  </dependencyManagement>
...
  <dependencies>
...
    <!-- step 2 -->
    <dependency>
      <groupId>com.helger.phase4</groupId>
      <artifactId>phase4-lib</artifactId>
    </dependency>
    <dependency>
      <groupId>com.helger.phase4</groupId>
      <artifactId>phase4-profile-peppol</artifactId>
    </dependency>
...
  </dependencies>
...
</project>
```

## Building from source

Apache Maven needed v3.6 or later and Java JDK 11 or later is required.
The solution is developed with [Adoptium](https://adoptium.net/) formerly known as [AdoptOpenJDK](https://adoptopenjdk.net/).

To build the whole package on the commandline use `mvn clean install -U`.

If you are importing this into your IDE and you get build errors, it maybe necessary to run `mvn process-sources` once in the `phase4-lib` subproject.
  Afterwards the folder `target/generated-sources/xjc` must be added to the source build path.
  When building only on the commandline, this is done automatically.


## Contributor guidelines

### Behaviour changes to connectivity defaults

Defaults that influence whether a previously-working deployment can still connect to a remote endpoint (TLS truststore, revocation check mode, redirect policy, default timeouts, hostname verification, etc.) are particularly easy to break silently. When a change tightens or alters such a default, follow the soft-deprecation procedure:

1. **Land the new behaviour behind a flag** for one minor version, with the old behaviour still the default.
2. **Log a warning** on the old code path that names the new flag and the version in which the default will flip.
3. **Flip the default** in the next minor version. Document the change in the release notes and in `Migrations.md`.

If a hard break is unavoidable, treat it as a major version change and document it loudly.

### Release notes convention for `HttpClientSettings` changes

Any commit that touches the default values of `HttpClientSettings`, `Phase4PeppolHttpClientSettings`, `Phase4BDEWHttpClientSettings`, or any other profile-specific `HttpClientSettings` subclass MUST add a **Behaviour change** bullet in the release notes for that version, even if the underlying change looks small. The 4.5.0 changelog showed why: a one-line removal of `TrustManagerTrustAll` inside the Peppol settings constructor was indistinguishable from the surrounding TLS 1.3 work in the release notes, and users only discovered the change at deployment time.

The bullet should call out:

* the class and the field/method affected,
* the old default and the new default,
* the recommended migration path (e.g. *"call `setSSLContextTrustAll()` to restore the previous behaviour"*).


## Dependencies

The following tables show the runtime dependencies of the different submodules.
The order is alphabetical by the artefact name.
Dependencies only needed for testing are NOT shown (e.g. JUnit).

### Dependencies `phase4-lib`

The `phase4-lib` depends at runtime on the following libraries:

| Artefact                                      | Vendor                          | URL |
| --------------------------------------------- | ------------------------------- | --- |
| org.eclipse.angus:angus-activation            | Eclipse Foundation AISBL        | https://eclipse-ee4j.github.io/angus-activation/ |
| org.eclipse.angus:angus-mail                  | Eclipse Foundation AISBL        | https://eclipse-ee4j.github.io/angus-mail/ |
| org.bouncycastle:bcpkix-jdk18on               | The Legion of the Bouncy Castle | https://www.bouncycastle.org/ |
| org.bouncycastle:bcprov-jdk18on               | The Legion of the Bouncy Castle | https://www.bouncycastle.org/ |
| org.bouncycastle:bcutil-jdk18on               | The Legion of the Bouncy Castle | https://www.bouncycastle.org/ |
| commons-codec:commons-codec                   | Apache Software Foundation      | https://commons.apache.org/proper/commons-codec/ |
| org.apache.commons:commons-secure-xml         | Apache Software Foundation      | https://commons.apache.org/proper/commons-secure-xml/ |
| org.apache.httpcomponents.client5:httpclient5 | Apache Software Foundation      | https://hc.apache.org/ |
| org.apache.httpcomponents.core5:httpcore5     | Apache Software Foundation      | https://hc.apache.org/ |
| org.apache.httpcomponents.core5:httpcore5-h2  | Apache Software Foundation      | https://hc.apache.org/ |
| jakarta.activation:jakarta.activation-api     | Eclipse Foundation AISBL        | https://jakarta.ee/specifications/activation/ |
| jakarta.mail:jakarta.mail-api                 | Eclipse Foundation AISBL        | https://jakarta.ee/specifications/mail/ |
| jakarta.xml.bind:jakarta.xml.bind-api         | Eclipse Foundation AISBL        | https://jakarta.ee/specifications/xml-binding/ |
| org.slf4j:jcl-over-slf4j                      | QOS.ch                          | https://www.slf4j.org/ |
| org.jspecify:jspecify                         | JSpecify                        | https://jspecify.dev/ |
| org.slf4j:jul-to-slf4j                        | QOS.ch                          | https://www.slf4j.org/ |
| com.helger.commons:ph-annotations             | Philip Helger                   | https://github.com/phax/ph-commons |
| com.helger.commons:ph-base                    | Philip Helger                   | https://github.com/phax/ph-commons |
| com.helger.commons:ph-bc                      | Philip Helger                   | https://github.com/phax/ph-commons |
| com.helger.commons:ph-cache                   | Philip Helger                   | https://github.com/phax/ph-commons |
| com.helger.commons:ph-collection              | Philip Helger                   | https://github.com/phax/ph-commons |
| com.helger.commons:ph-commons                 | Philip Helger                   | https://github.com/phax/ph-commons |
| com.helger.commons:ph-config                  | Philip Helger                   | https://github.com/phax/ph-commons |
| com.helger.commons:ph-dao                     | Philip Helger                   | https://github.com/phax/ph-commons |
| com.helger.commons:ph-datetime                | Philip Helger                   | https://github.com/phax/ph-commons |
| com.helger.commons:ph-diagnostics             | Philip Helger                   | https://github.com/phax/ph-commons |
| com.helger.commons:ph-http                    | Philip Helger                   | https://github.com/phax/ph-commons |
| com.helger.web:ph-httpclient                  | Philip Helger                   | https://github.com/phax/ph-web |
| com.helger.commons:ph-io                      | Philip Helger                   | https://github.com/phax/ph-commons |
| com.helger.commons:ph-jaxb                    | Philip Helger                   | https://github.com/phax/ph-commons |
| com.helger.commons:ph-jaxb-adapter            | Philip Helger                   | https://github.com/phax/ph-commons |
| com.helger.commons:ph-json                    | Philip Helger                   | https://github.com/phax/ph-commons |
| com.helger.web:ph-mail                        | Philip Helger                   | https://github.com/phax/ph-web |
| com.helger.commons:ph-mime                    | Philip Helger                   | https://github.com/phax/ph-commons |
| com.helger.schedule:ph-mini-quartz            | Philip Helger                   | https://github.com/phax/ph-schedule |
| com.helger.web:ph-network                     | Philip Helger                   | https://github.com/phax/ph-web |
| com.helger.photon:ph-oton-audit               | Philip Helger                   | https://github.com/phax/ph-oton |
| com.helger.photon:ph-oton-io                  | Philip Helger                   | https://github.com/phax/ph-oton |
| com.helger.photon:ph-oton-security            | Philip Helger                   | https://github.com/phax/ph-oton |
| com.helger.schedule:ph-schedule               | Philip Helger                   | https://github.com/phax/ph-schedule |
| com.helger.commons:ph-scopes                  | Philip Helger                   | https://github.com/phax/ph-commons |
| com.helger.commons:ph-security                | Philip Helger                   | https://github.com/phax/ph-commons |
| com.helger.web:ph-servlet                     | Philip Helger                   | https://github.com/phax/ph-web |
| com.helger.commons:ph-statistics              | Philip Helger                   | https://github.com/phax/ph-commons |
| com.helger.telemetry:ph-telemetry             | Philip Helger                   | https://github.com/phax/ph-telemetry |
| com.helger.masterdata:ph-tenancy              | Philip Helger                   | https://github.com/phax/ph-masterdata |
| com.helger.commons:ph-text                    | Philip Helger                   | https://github.com/phax/ph-commons |
| com.helger.commons:ph-typeconvert             | Philip Helger                   | https://github.com/phax/ph-commons |
| com.helger.commons:ph-url                     | Philip Helger                   | https://github.com/phax/ph-commons |
| com.helger.web:ph-web                         | Philip Helger                   | https://github.com/phax/ph-web |
| com.helger.commons:ph-xml                     | Philip Helger                   | https://github.com/phax/ph-commons |
| com.helger.xsd:ph-xsds-xlink                  | Philip Helger                   | https://github.com/phax/ph-xsds |
| com.helger.xsd:ph-xsds-xml                    | Philip Helger                   | https://github.com/phax/ph-xsds |
| com.helger.xsd:ph-xsds-xmldsig                | Philip Helger                   | https://github.com/phax/ph-xsds |
| com.helger.web:ph-xservlet                    | Philip Helger                   | https://github.com/phax/ph-web |
| org.slf4j:slf4j-api                           | QOS.ch                          | https://www.slf4j.org/ |
| org.apache.wss4j:wss4j-ws-security-common     | Apache Software Foundation      | https://ws.apache.org/wss4j/ |
| org.apache.wss4j:wss4j-ws-security-dom        | Apache Software Foundation      | https://ws.apache.org/wss4j/ |
| org.apache.santuario:xmlsec                   | Apache Software Foundation      | https://santuario.apache.org/ |

### Dependencies `phase4-peppol-client`

The submodule `phase4-peppol-client` **adds** the following libraries on top of `phase4-lib`:

| Artefact                                        | Vendor                          | URL |
| ----------------------------------------------- | ------------------------------- | --- |
| com.helger.peppol:bdxr-id                       | Philip Helger                   | https://github.com/phax/peppol-commons |
| dnsjava:dnsjava                                 | dnsjava Team                    | https://github.com/dnsjava/dnsjava |
| com.helger.peppol:edelivery-commons             | Philip Helger                   | https://github.com/phax/peppol-commons |
| com.helger.peppol:edelivery-id                  | Philip Helger                   | https://github.com/phax/peppol-commons |
| com.helger.peppol:edelivery-sbdh                | Philip Helger                   | https://github.com/phax/peppol-commons |
| jakarta.xml.soap:jakarta.xml.soap-api           | Eclipse Foundation AISBL        | https://jakarta.ee/specifications/soap-attachments/ |
| jakarta.xml.ws:jakarta.xml.ws-api               | Eclipse Foundation AISBL        | https://jakarta.ee/specifications/xml-web-services/ |
| com.helger.peppol:peppol-commons                | Philip Helger                   | https://github.com/phax/peppol-commons |
| com.helger.peppol:peppol-directory-businesscard | Philip Helger                   | https://github.com/phax/peppol-commons |
| com.helger.peppol:peppol-id                     | Philip Helger                   | https://github.com/phax/peppol-commons |
| com.helger.peppol:peppol-id-datatypes           | Philip Helger                   | https://github.com/phax/peppol-commons |
| com.helger.peppol:peppol-reporting-api          | Philip Helger                   | https://github.com/phax/peppol-reporting |
| com.helger.peppol:peppol-sbdh                   | Philip Helger                   | https://github.com/phax/peppol-commons |
| com.helger.peppol:peppol-smp-client             | Philip Helger                   | https://github.com/phax/peppol-commons |
| com.helger.peppol:peppol-smp-datatypes          | Philip Helger                   | https://github.com/phax/peppol-commons |
| com.helger.cii:ph-cii-d16b                      | Philip Helger                   | https://github.com/phax/ph-cii |
| com.helger.diver:ph-diver-api                   | Philip Helger                   | https://github.com/phax/ph-diver |
| com.helger.web:ph-dns                           | Philip Helger                   | https://github.com/phax/ph-web |
| com.helger:ph-nss                               | Philip Helger                   | https://github.com/phax/ph-nss |
| com.helger:ph-sbdh                              | Philip Helger                   | https://github.com/phax/ph-sbdh |
| com.helger.schematron:ph-schematron-api         | Philip Helger                   | https://github.com/phax/ph-schematron |
| com.helger.schematron:ph-schematron-isosch      | Philip Helger                   | https://github.com/phax/ph-schematron |
| com.helger.schematron:ph-schematron-model       | Philip Helger                   | https://github.com/phax/ph-schematron |
| com.helger.schematron:ph-schematron-pure        | Philip Helger                   | https://github.com/phax/ph-schematron |
| com.helger.schematron:ph-schematron-saxon       | Philip Helger                   | https://github.com/phax/ph-schematron |
| com.helger.schematron:ph-schematron-schxslt     | Philip Helger                   | https://github.com/phax/ph-schematron |
| com.helger.schematron:ph-schematron-schxslt2    | Philip Helger                   | https://github.com/phax/ph-schematron |
| com.helger.schematron:ph-schematron-xslt        | Philip Helger                   | https://github.com/phax/ph-schematron |
| com.helger.ubl:ph-ubl21                         | Philip Helger                   | https://github.com/phax/ph-ubl |
| com.helger.ubl:ph-ubl23                         | Philip Helger                   | https://github.com/phax/ph-ubl |
| com.helger.xsd:ph-xsds-bdxr-smp1                | Philip Helger                   | https://github.com/phax/ph-xsds |
| com.helger.xsd:ph-xsds-bdxr-smp2                | Philip Helger                   | https://github.com/phax/ph-xsds |
| com.helger.xsd:ph-xsds-ccts-cct-schemamodule    | Philip Helger                   | https://github.com/phax/ph-xsds |
| com.helger.xsd:ph-xsds-wsaddr                   | Philip Helger                   | https://github.com/phax/ph-xsds |
| com.helger.xsd:ph-xsds-xades132                 | Philip Helger                   | https://github.com/phax/ph-xsds |
| com.helger.xsd:ph-xsds-xades141                 | Philip Helger                   | https://github.com/phax/ph-xsds |
| com.helger.xsd:ph-xsds-xmldsig11                | Philip Helger                   | https://github.com/phax/ph-xsds |
| com.helger.phive:phive-api                      | Philip Helger                   | https://github.com/phax/phive |
| com.helger.phive.rules:phive-rules-api          | Philip Helger                   | https://github.com/phax/phive-rules |
| com.helger.phive.rules:phive-rules-en16931      | Philip Helger                   | https://github.com/phax/phive-rules |
| com.helger.phive.rules:phive-rules-peppol       | Philip Helger                   | https://github.com/phax/phive-rules |
| com.helger.phive.rules:phive-rules-shared       | Philip Helger                   | https://github.com/phax/phive-rules-shared |
| com.helger.phive:phive-xml                      | Philip Helger                   | https://github.com/phax/phive |
| com.helger.phive:phive-xml-source               | Philip Helger                   | https://github.com/phax/phive |
| net.sf.saxon:Saxon-HE                           | Saxonica                        | https://github.com/Saxonica/Saxon-HE |
| name.dmaus.schxslt:schxslt                      | David Maus                      | https://github.com/schxslt |
| name.dmaus.schxslt:schxslt2                     | David Maus                      | https://codeberg.org/schxslt/schxslt2 |
| com.helger.peppol:smp-client-base               | Philip Helger                   | https://github.com/phax/peppol-commons |
| org.xmlresolver:xmlresolver                     | Norman Walsh                    | https://github.com/xmlresolver/ |

### Dependencies `phase4-peppol-servlet`

The submodule `phase4-peppol-servlet` **adds** the following libraries on top of `phase4-lib`:

| Artefact                                        | Vendor                          | URL |
| ----------------------------------------------- | ------------------------------- | --- |
| com.helger.peppol:bdxr-id                       | Philip Helger                   | https://github.com/phax/peppol-commons |
| dnsjava:dnsjava                                 | dnsjava Team                    | https://github.com/dnsjava/dnsjava |
| com.helger.peppol:edelivery-commons             | Philip Helger                   | https://github.com/phax/peppol-commons |
| com.helger.peppol:edelivery-id                  | Philip Helger                   | https://github.com/phax/peppol-commons |
| com.helger.peppol:edelivery-sbdh                | Philip Helger                   | https://github.com/phax/peppol-commons |
| jakarta.xml.soap:jakarta.xml.soap-api           | Eclipse Foundation AISBL        | https://jakarta.ee/specifications/soap-attachments/ |
| jakarta.xml.ws:jakarta.xml.ws-api               | Eclipse Foundation AISBL        | https://jakarta.ee/specifications/xml-web-services/ |
| com.helger.peppol:peppol-commons                | Philip Helger                   | https://github.com/phax/peppol-commons |
| com.helger.peppol:peppol-directory-businesscard | Philip Helger                   | https://github.com/phax/peppol-commons |
| com.helger.peppol:peppol-id                     | Philip Helger                   | https://github.com/phax/peppol-commons |
| com.helger.peppol:peppol-id-datatypes           | Philip Helger                   | https://github.com/phax/peppol-commons |
| com.helger.peppol:peppol-reporting-api          | Philip Helger                   | https://github.com/phax/peppol-reporting |
| com.helger.peppol:peppol-sbdh                   | Philip Helger                   | https://github.com/phax/peppol-commons |
| com.helger.peppol:peppol-smp-client             | Philip Helger                   | https://github.com/phax/peppol-commons |
| com.helger.peppol:peppol-smp-datatypes          | Philip Helger                   | https://github.com/phax/peppol-commons |
| com.helger.web:ph-dns                           | Philip Helger                   | https://github.com/phax/ph-web |
| com.helger:ph-nss                               | Philip Helger                   | https://github.com/phax/ph-nss |
| com.helger:ph-sbdh                              | Philip Helger                   | https://github.com/phax/ph-sbdh |
| com.helger.xsd:ph-xsds-bdxr-smp1                | Philip Helger                   | https://github.com/phax/ph-xsds |
| com.helger.xsd:ph-xsds-bdxr-smp2                | Philip Helger                   | https://github.com/phax/ph-xsds |
| com.helger.xsd:ph-xsds-ccts-cct-schemamodule    | Philip Helger                   | https://github.com/phax/ph-xsds |
| com.helger.xsd:ph-xsds-wsaddr                   | Philip Helger                   | https://github.com/phax/ph-xsds |
| com.helger.xsd:ph-xsds-xades132                 | Philip Helger                   | https://github.com/phax/ph-xsds |
| com.helger.xsd:ph-xsds-xades141                 | Philip Helger                   | https://github.com/phax/ph-xsds |
| com.helger.xsd:ph-xsds-xmldsig11                | Philip Helger                   | https://github.com/phax/ph-xsds |
| com.helger.peppol:smp-client-base               | Philip Helger                   | https://github.com/phax/peppol-commons |
