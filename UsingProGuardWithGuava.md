# Using ProGuard or R8 with Guava

Guava is a sizable JAR file, and your app typically uses only a small portion of
it. To strip unused Guava classes and methods from your application, use R8
(enabled by default for Android release builds) or
[ProGuard](https://www.guardsquare.com/proguard).

## Bundled consumer rules

Since Guava 33.7.0, `guava-android` JAR artifacts bundle consumer ProGuard and
R8 rules under `META-INF/proguard/*.pro`. The Android Gradle Plugin (R8) applies
these rules automatically, so Android builds using Guava 33.7.0 and later do not
need to copy manual keep rules into their own configuration.

## Non-AGP builds and older releases

If your build tool does not automatically consume `META-INF/proguard/*.pro`
files from dependency JARs, extract the bundled `.pro` files directly from your
Guava JAR (Guava 33.7.0 and later) or browse the authoritative `.pro` files in
the [Guava repository][guava-proguard]. If you use an older `guava-android`
release (before 33.7.0), upgrade to 33.7.0 or later, or adapt the `.pro` files
from the [Guava repository][guava-proguard].

We welcome feedback on your experiences using ProGuard or R8 with Guava so we
can keep this page accurate.

[guava-proguard]: https://github.com/google/guava/tree/master/proguard
