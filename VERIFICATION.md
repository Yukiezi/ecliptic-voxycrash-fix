# Verification before build

Three independent checks were completed before considering a build:

1. **Crash bytecode check (uploaded Voxy 0.2.19-beta jar).** Inspected `ModelFactory$ModelBlockStatePair`: it is a record exposing `model()` and `state()`. Also confirmed Voxy contains the separate `me.cortex.voxy.common.util.Pair` class. This matches the incompatible runtime element types.
2. **Failing mixin bytecode check (uploaded Ecliptic Seasons Fabricated 26.2 / 0.15.5.1 jar).** Inspected `MixinModelFactory.eclipticseasons$rebuildTintTable$Impl`; its loop has a direct `checkcast Pair` before reading `right()`. That is the crash mechanism.
3. **Upstream source and registration check.** Retrieved the Ecliptic Seasons Fabricated `26.2` source from its GitHub repository. The corresponding source includes the accessor and handles `ModelBlockStatePair`; the client mixin config registers that accessor. This independently confirms the intended compatibility path and the correct mixin registration.

## Build status

**Not built.** The target repository was empty and now contains patch documentation only; it does not contain the Ecliptic Seasons Gradle project or wrapper. I did not compile or claim a replacement jar. Apply the documented source patch to the matching Ecliptic Seasons 26.2 source checkout and run its Gradle build there.
