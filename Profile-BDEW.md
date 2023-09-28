The BDEW AS4 profile is independent from CEF and Peppol.

Underlying specification can be obtained from the Bundesnetzagentur in Germany.

See https://www.bundesnetzagentur.de/DE/Beschlusskammern/1_GZ/BK6-GZ/2021/BK6-21-282/Mitteilung02/AS4%20Profil.pdf?__blob=publicationFile&v=1 for the official AS4 profile description.

The BDEW profile was kindly contributed by [Gregor Scholtysik](https://github.com/sopgreg)

Note: the BDEW profile is **NOT** fully supported out-of-the box by phase4. It just provides all the interfaces that makes it *possible* to perform a BDEW compliant message exchange.
  Especially all the code related to the Key Exchange is currently not supported by the underlying WSS4J library, but all the hooks are present to implement it yourself.

## Profiles

This submodule comes with one profile:
* ID `bdew` (since v2.1.0) - "BDEW"

## Maven Coordinates

```xml
    <dependency>
      <groupId>com.helger.phase4</groupId>
      <artifactId>phase4-profile-bdew</artifactId>
      <version>x.y.z</version>
    </dependency>
```
