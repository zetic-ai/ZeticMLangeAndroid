# Zetic MLange Android

This repository distributes public Android artifacts for the Zetic MLange SDK.
Each SDK version is published as a GitHub Release. Release assets use a flat
layout, so Android and Flutter consumers resolve them through a Gradle Ivy
pattern repository and Gradle module metadata.

## Install

Add this repository to the consuming Android application's repository list.
Keep `google()` and `mavenCentral()` because MLange has public Android and
Kotlin dependencies outside this release.

```kotlin
dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.PREFER_SETTINGS)
    repositories {
        google()
        mavenCentral()
        ivy {
            name = "ZeticMLangeAndroidGitHubRelease"
            url = uri("https://github.com/zetic-ai/ZeticMLangeAndroid/releases/download")
            patternLayout {
                artifact("[revision]/[artifact]-[revision](-[classifier]).[ext]")
            }
            metadataSources {
                gradleMetadata()
            }
            content {
                includeGroup("com.zeticai.mlange")
                includeGroup("com.zeticai.mlange.backend")
            }
        }
    }
}
```

Then declare the SDK as usual:

```kotlin
dependencies {
    implementation("com.zeticai.mlange:mlange:1.15.0")
}
```

The tag and version must match. For example, Gradle resolves the aggregate
metadata for `1.15.0` from
`releases/download/1.15.0/mlange-1.15.0.module` and follows its transitive
dependencies from the same release.

## Integrity and provenance

Every release includes `release-manifest.json` and `SHA256SUMS`.
`SHA256SUMS` lists the SHA-256 digest of every release asset except the
Maven-layout publication ZIP and `SHA256SUMS` itself. The manifest records the
ZIP's digest instead (`publication_bundle`).

From `1.15.1`, the manifest uses `schema_version` 2 and records:

- `version` and `release_repository`
- `publication_bundle`: the name, size (`size_bytes`), and SHA-256 digest
  (`sha256`) of the Maven-layout publication ZIP attached to the release
- `assets`: for every published asset, its `name`, Maven `group` and `module`,
  size (`size_bytes`), and SHA-256 digest (`sha256`)

Releases up to and including `1.15.0` keep their original `schema_version` 1
manifests. Those also carry source provenance fields (source SDK commit, build
infrastructure commit, and native dependency pin) in a `source` block, with the
publication bundle digest nested inside it.

Binary artifacts are release assets only; they are never committed to this Git
repository.
