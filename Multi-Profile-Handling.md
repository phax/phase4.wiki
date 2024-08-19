This page describes the best practices for dealing with multi AS4 profiles (like Peppol and CEF) in parallel.

Generally it makes a difference if you are sending or receiving.
Additionally, not all profiles can easily be combined out of the box (e.g. BDEW has specific requirements).

## General considerations

The following aspects need to be considered when dealing with multi AS4 profiles
* Different key material
* Different `IAS4Profile`
* Different PMode parameters and requirements

## Sending considerations

Each AS4 profile comes with its own special sender builder (via the `phase4-**profile**-client` module).
As the sending of the document can usually be triggered without additional context, 
  all required parameters may simply be provided to the builder directly and will apply to sending exactly that instance. 

## Receiving considerations

TODO
