This page describes the best practices for dealing with multi AS4 profiles (like Peppol and CEF) in parallel.

Generally it makes a difference if you are sending or receiving.
Additionally, not all profiles can easily be combined out of the box (e.g. BDEW has specific requirements).

## General considerations

The following aspects need to be considered when dealing with multi AS4 profiles
* Different key material (key store and trust store)
* Different `IAS4Profile`
* Different PMode parameters and requirements
* Different http/https settings (TLS, timeouts etc.)
* Different validations on the message integrity

## Sending considerations

Each AS4 profile comes with its own special sender builder (via the `phase4-{profile}-client` module).
As the sending of the document can usually be triggered without additional context, 
  all required parameters may simply be provided to the builder directly and will apply to sending exactly that instance:
  
* `.cryptoFactory(...)`, `.cryptoFactorySign(...)` and `.cryptoFactoryCrypt (...)` to define key store and trust store for signing and/or encryption
* `.pmode(...)` or `.pmodeResolve(...)` to set the PMode parameters/templates
* `.as4Profile(...)` to set the AS4 profile ID (since v2.8.2) - please note: implicitly uses the PMode Resolver to do the job. So if you use a custom `IPModeResolver`, please make sure to use the correct AS4 profile there.
* `.httpClientFactory(...)`, `.httpRetrySettings(...)`and `.customHttpPoster(...)` to define HTTP specific settings

## Receiving considerations

For receiving, the setup is a bit more tricky.

There are some general decisions to be made to handle multiple profiles on reception:
* Use a different host name/path (aka Request URL) for each profile (e.g. `https://example.org/as4/peppol` and `https://example.org/as4/cef`)
    * Handle each Request URL by a *different Servlet* - that's the easiest way, because it just means configuring each Servlet once statically for each profile
    * Handle each Request URL by the *same Servlet* - than some kind of differentiation is needed per reception, based on the request URL (or the proxied request URL)
* Use the same request URL for each profile and differentiate based on the message content
    * This is not recommended because it becomes more difficult, especially if not just UserMessages are exchanged but also PullRequests. Also the different requirements on signing and encryption may further complicate the correct determination of the profile to be used.
    * Also some AS4 profiles mandate the usage of specific HTTP/TLS settings, which is easiest to configure per domain name
    
Implementation details: TODO
