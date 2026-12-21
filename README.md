# Detekt Import Customs

Detekt Import Customs adds directional dependency restrictions to Kotlin
projects. Each restriction selects source packages and reports both imports and
fully qualified references to forbidden packages.

## Installation

Versioned artifacts are published to GitHub Packages. Add the repository and
plugin dependency to the consuming project:

```kotlin
repositories {
    maven {
        url = uri("https://maven.pkg.github.com/kmtr/detekt-rule-import-customs")
        credentials {
            username = providers.environmentVariable("GITHUB_ACTOR").orNull
            password = providers.environmentVariable("GITHUB_TOKEN").orNull
        }
    }
}

dependencies {
    detektPlugins("com.github.kmtr.detektimportcustoms:detekt-import-customs:1.0.0")
}
```

GitHub Packages requires a token with package read access, including for public
packages. For local development, `mise run publish-repository` creates a Maven
repository under `build/repository`; `mise run publish-local` installs the same
artifact into Maven Local.

## Configuration

Rule set and rule IDs must match `ImportCustoms` and
`ForbiddenDependency` respectively:

```yaml
ImportCustoms:
  ForbiddenDependency:
    active: true
    restrictions:
      - from: '^com\.example\.pattern(?:\..*)?'
        deny:
          - '^com\.example\.package2(?:\..*)?'
          - '^com\.example\.lib\.package3(?:\..*)?'
        allow:
          - '^com\.example\.package2\.publicapi(?:\..*)?'
        message: 'Depend on the domain API instead.'
```

Each restriction supports the following properties:

- `from` selects source packages.
- `deny` contains forbidden reference patterns and must not be empty.
- `allow` optionally makes exceptions to `deny`.
- `message` optionally adds migration guidance to findings.

Expressions are Kotlin regular expressions and match the complete package or
import name. Configuration is validated when Detekt creates the rule, so
malformed entries and invalid expressions fail with the property path.

The example prevents `com.example.pattern` and its subpackages from importing
anything in `com.example.package2` or `com.example.lib.package3`, except for
the explicitly allowed `com.example.package2.publicapi` package. Using a fully
qualified reference instead of an import is subject to the same restriction.

## Compatibility

The plugin targets Detekt 1.23.8 and is built with Kotlin 2.5.0 and JDK 25.
The published JAR now contains JVM 25 bytecode. Run Detekt on JDK 25 or
later to load it. This requirement applies to the process running Detekt,
independently of the JVM target of the code being analyzed.

Detekt 2.0 uses a binary-incompatible extension API and is not supported by
this artifact while the 2.0 line remains in alpha. A separate artifact or a
major release will be required for Detekt 2.0 support.

## Development

The required Temurin JDK and Gradle versions are managed with
[mise](https://mise.jdx.dev/). Install the toolchain and run the checks with:

```shell
mise install
mise run test
mise run build
mise run test-snippets
mise run publish-repository
```

Run `mise tasks` to list all available project tasks. CI runs the same
mise tasks. Keep the Gradle version aligned with the checked-in Gradle
Wrapper.

When updating the JVM target, align Java and Kotlin in `build.gradle.kts`
and update the JDK in `mise.toml`. Verify the published rule class with
`javap -verbose` after running `mise run publish-repository`. Its class-file
major version should be 69 for Java 25.
