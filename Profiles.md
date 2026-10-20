To handle common parts of AS4 PModes this project uses so called "profiles".
Profiles are very similar to PModes but they don't necessarily contain all information of a PMode but leave room for dynamic injections like certificates or URLs as e.g. required by the Dynamic Discovery mechanism of Peppol.

## Supported Profiles out of the box

Currently the following profiles are provided out of the box, in alphabetic order:

* BDEW in submodule `phase4-profile-bdew` (since v2.1.0)
  * See [[Profile BDEW]] for further details
* CEF in submodule `phase4-profile-cef`
  * See [[Profile CEF]] for further details
* DBNAlliance in submodule `phase4-profile-dbnalliance` (since v2.7.0)
  * See [[Profile DBNAlliance]] for further details
* eDelivery AS4 2.0 in submodule `phase4-profile-edelivery2` (since v4.4.0)
  * See [[Profile eDelivery2]] for further details
* ENTSOG in submodule `phase4-profile-entsog` (since v0.14.0)
  * See [[Profile ENTSOG]] for further details
* HR eDelivery in submodule `phase4-profile-hredelivery` (since v4.0.2)
  * See [[Profile HR eDelivery]] for further details
* Nemhandel in submodule `phase4-profile-nemhandel` (since v4.8.2)
  * Based on the Peppol profile; see the `docs` folder of the submodule for the specifications
* Peppol in submodule `phase4-profile-peppol`
  * See [[Profile Peppol]] for further details

## Developing custom profiles

If you want to create your own profile, you need to provide an [SPI](https://docs.oracle.com/javase/tutorial/sound/SPI-intro.html) implementation of the `phase4-lib` interface `com.helger.phase4.profile.IAS4ProfileRegistrarSPI`. See the above mentioned predefined profiles as examples on how to do that.
This is e.g. how it was done in the ENTSOG case: https://github.com/phax/phase4/blob/master/phase4-profile-entsog/src/main/java/com/helger/phase4/profile/entsog/AS4ENTSOGProfileRegistarSPI.java

If multiple AS4 profiles are available at runtime, and you need to choose a different default profile, use this code snippet:

```java
AS4ProfileSelector.setCustomDefaultAS4ProfileID (profileID);
```

If you have developed an AS4 profile that you want to share with the community, feel free to ping me.
I am always happy to onboard external contributions, as long as you agree to the [[License]] terms.
