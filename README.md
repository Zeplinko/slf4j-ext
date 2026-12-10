# SLF4J Ext

[![Maven Central](https://img.shields.io/maven-central/v/org.zeplinko/slf4j-ext)](https://central.sonatype.com/artifact/org.zeplinko/slf4j-ext)
[![License](https://img.shields.io/github/license/Zeplinko/slf4j-ext)](LICENSE)

Zeplinko SLF4J Ext adds scoped MDC to SLF4J. Put diagnostic context in a try-with-resources block, and it is removed from the MDC when the block ends, even if the block throws.

It is part of [Zeplinko](https://github.com/Zeplinko), a home for independent open-source projects that share one set of rules for licensing, releases and security.

## Install

The library is on Maven Central as `org.zeplinko:slf4j-ext`. The latest release is 1.1.0, and it needs Java 11 or later.

Maven:

```xml
<dependency>
  <groupId>org.zeplinko</groupId>
  <artifactId>slf4j-ext</artifactId>
  <version>1.1.0</version>
</dependency>
```

Gradle:

```kotlin
implementation("org.zeplinko:slf4j-ext:1.1.0")
```

It uses the SLF4J API your application already has (it is built against SLF4J 2.0.13) and brings in no other dependencies. On the module path, add `requires zeplinko.slf4j.ext;`.

## Usage

One entry:

```java
try (MDCExt.MDCExtCloseable ignored = MDCExt.putCloseable("requestId", requestId)) {
    log.info("Order placed"); // logged with requestId
}
// requestId is no longer in the MDC here
```

Several entries at once, with `MDCExt.entry`. Unlike `Map.entry`, it accepts a `null` value and passes it to the MDC. Whether the MDC can store a `null` depends on your SLF4J binding: reload4j's can't, and throws. If `putCloseable` throws partway, the entries it already added stay in the MDC.

```java
try (MDCExt.MDCExtCloseable ignored = MDCExt.putCloseable(
        MDCExt.entry("requestId", requestId),
        MDCExt.entry("customerId", customerId))) {
    log.info("Two entries");
}
```

Or from a map:

```java
try (MDCExt.MDCExtCloseable ignored = MDCExt.putCloseable(Map.of("requestId", requestId))) {
    log.info("From a map");
}
```

The block reads the map's keys again when it closes. Don't change the map inside the block, or pass a copy; an immutable map such as `Map.of(...)` is safe.

Closing the block removes its keys from the MDC. It doesn't restore a value that a key had before the block.

The `putCloseable(Map.Entry...)` overload is deprecated; use `MDCExt.entry` instead of `Map.entry`.

## Documentation

- [API reference](https://javadoc.io/doc/org.zeplinko/slf4j-ext/1.1.0): the Javadoc for 1.1.0. Each release on Maven Central also ships a Javadoc jar, so your IDE shows it.
- [Releases](https://github.com/Zeplinko/slf4j-ext/releases): what changed in each version.

## Build from source

The library is built with the Maven wrapper on JDK 11 or later:

```sh
make build   # formats the code with Spotless, then builds the jar
make test    # runs the tests
```

## Contributing

Issues and pull requests are welcome. Read the [contributing guide](https://github.com/Zeplinko/.github/blob/HEAD/CONTRIBUTING.md) first, and open pull requests against `develop`.

## Security

Please don't report vulnerabilities in public issues. Use **Security › Report a vulnerability** on this repository, as described in the [security policy](https://github.com/Zeplinko/.github/blob/HEAD/SECURITY.md).

## License

SLF4J Ext is released under the [Apache License 2.0](LICENSE).
