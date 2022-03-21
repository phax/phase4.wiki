Per now the following known limitations exist:
* The SMP lookup part does not work with Java 17 out of the box, because the Peppol SMP enforces the usage of SHA-1 as the signature method and digest method
* phase4 is not a standalone project but a library that you need to manually integrate into your system 
* AS4 Multi-hop is not implemented
* AS4 Split and join is not implemented
