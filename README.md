# kotlin-platform
kotlin-platform is the library that supports Platform functionality for the Java VM on desktop and Android devices.

## Directory Layout
* _dash-sdk-android_ - This is for the Dash SDK that supports platform for all Android architectures
* _dash-sdk-bindings_ - This generates the primary Dash SDK header and the shared library for Java bindings for the local machine
* _dash-sdk-java_ - This is for the Dash SDK that supports platform for the local environment
* _dpp_ - This is the Kotlin Dash SDK for Platfrom
  * This is a more simple interface than `dash-sdk-java` that supports the needs of the DashPay app which uses `dpns` and `dashpay` data contracts.
  * It depends on `dash-sdk-java` and `dash-sdk-android` if targeting android
* _examples_ - Contains many example programs that perform some platform operations
* _platform-mobile_ - A rust crate used by `dash-sdk-android` and `dash-sdk-java` that supports many Platform DAPI operations
* _tools_ - a module that contains the WalletTool program

## Build Instructions
The sibling `../platform` checkout must use `HashEngineering/platform`, branch
`ferment-5.1.0-rc.1`, at the commit in `platform-revision.txt`. This includes upstream
Platform `v5.1.0-rc.1` and the Ferment/JNI compatibility patches. CI uses the same
revision; the Platform commit must be pushed before running CI for an updated pin.
Desktop Rust uses `1.98.1`; Android uses `nightly-2026-09-24` with `rust-src`.

```bash
git clone --branch ferment-5.1.0-rc.1 https://github.com/HashEngineering/platform.git ../platform
git -C ../platform checkout --detach "$(cat platform-revision.txt)"
```

See [dash-sdk-bindings readme](dash-sdk-bindings/README.md) for build instructions of the basic bindings system. 
Perform these steps first.

### Java Bindings for Desktop
See [dash-sdk-java readme](dash-sdk-java/README.md) for build instructions of the Java bindings.
Perform these steps second.
* This will generate the Java classes for the Java bindings and the shared library that
supports the current environment
* There are currently problems when running on Linux 64-bit systems.  Mac M1 systems work well.  No other systems have been tested.

### Java Bindings for Android

Build the android libraries for the local machine (only works on Mac)
```bash
./gradlew publishToMavenLocal
```
The `5.1.0` build in this branch is for Maven Local. To publish a future
`-SNAPSHOT` build to Sonatype Snapshots, first set a `-SNAPSHOT` Maven version:
1) Verify release & deploy configuration
```bash
./gradlew jreleaserConfig
```
2) Ensure a clean deployment
```bash
./gradlew clean
```
3) Generate all needed code for SWIG and Protobuf
```bash
./gradlew generateSWIG && ./gradlew generateProto
```
4) Stage all artifacts to a local directory
```bash
./gradlew publish
```
5) Deploy and release
```bash
./gradlew jreleaserDeploy
```

### GitHub Packages publication

GitHub Packages uses the existing `org.dashj.platform` Maven publications:

| Module | Maven artifact | Format |
| --- | --- | --- |
| `dash-sdk-java` | `org.dashj.platform:dash-sdk-java:5.1.0` | JAR |
| `dpp` | `org.dashj.platform:dash-sdk-kotlin:5.1.0` | JAR |
| `dash-sdk-android` | `org.dashj.platform:dash-sdk-android:5.1.0` | release AAR |

The [manual publish workflow](.github/workflows/publish-github-packages.yml) runs only
from `main` after its operator types `publish`. It builds and verifies the Android
native libraries before uploading with the workflow's `GITHUB_TOKEN` (`packages: write`).
Merging this configuration does not publish a package. The version remains `5.1.0`.

For a deliberate local upload, use a GitHub personal access token **(classic)** with
`write:packages` and access to `dashpay/kotlin-platform`. Supply credentials through
environment variables; do not commit them:

```bash
export GITHUB_ACTOR=YOUR_GITHUB_USERNAME
export GITHUB_TOKEN=YOUR_CLASSIC_PAT
./gradlew \
  :dash-sdk-java:publishMavenJavaPublicationToGitHubPackagesRepository \
  :dpp:publishMavenJavaPublicationToGitHubPackagesRepository \
  :dash-sdk-android:publishReleasePublicationToGitHubPackagesRepository \
  -PenableGitHubPackagesPublishing=true -PskipSigning
```

The opt-in property adds only the GitHub Packages destination. Without it, the
existing `./gradlew publish` stages artifacts locally for JReleaser/Sonatype and
does not contact GitHub Packages. The GitHub upload command uses only the named
GitHub Packages publication tasks, so it does not run `jreleaserDeploy`.

### Use in other projects
```groovy
dppVersion = "5.1.0"
dependencies {
    implementation "org.dashj.platform:dash-sdk-java:$dppVersion"
    implementation "org.dashj.platform:dash-sdk-kotlin:$dppVersion" // dpp
    implementation "org.dashj.platform:dash-sdk-android:$dppVersion" // for android only
}
```

For `dash-wallet`, add the authenticated Maven repository to its Gradle repository
configuration (for example, `dependencyResolutionManagement.repositories` in
`settings.gradle`), ahead of resolving the three dependencies above:

```groovy
maven {
    url = uri('https://maven.pkg.github.com/dashpay/kotlin-platform')
    credentials {
        username = System.getenv('GITHUB_ACTOR')
        password = System.getenv('GITHUB_TOKEN')
    }
    content { includeGroup('org.dashj.platform') }
}
```

For local `dash-wallet` builds, set `GITHUB_ACTOR` to your GitHub username and
`GITHUB_TOKEN` to a personal access token **(classic)** with `read:packages` and
access to the package repository. GitHub Packages requires authentication even
when the Maven package is public. A `dash-wallet` GitHub Actions job can use its
own `GITHUB_TOKEN` with `packages: read` only if that repository has been granted
read access to the package; otherwise supply an authorized classic PAT as a
repository secret. Do not put tokens in the build script or tracked properties.

### Operating Systems
Currently only building for Android on a Mac is supported.

| **build system**     | **Android (arm32)**       | **Android (arm64)** | **Android (x86)**         | **Android (x86_64)** | **Windows (x86_64)** | **Mac (arm64)** | **Mac (x86_64)** | **Linux (arm64)** | **Linux (x86_64)** |
|----------------------|---------------------------|---------------------|---------------------------|----------------------|----------------------|-----------------|------------------|-------------------|--------------------|
| **Mac (arm64)**      | No 32-bit support Crashes |                     | No 32-bit support Crashes | Yes                  | N/A                  | Yes             | N/A              | N/A               | N/A                |
| **Mac (x86_64)**     | N/A                       | N/A                 | N/A                       | N/A                  | N/A                  | N/A             | N/A              | N/A               | N/A                |
| **Linux (arm64)**    | N/A                       | N/A                 | N/A                       | N/A                  | N/A                  | N/A             | N/A              | N/A               | N/A                |
| **Linux (x86_64)**   | No 32-bit support Crashes | No Crashes          | No 32-bit support Crashes | No Crashes           | N/A                  | N/A             | N/A              | N/A               | N/A                |
| **Windows (x86_64)** | Not supported             | Not supported       | Not supported             | Not supported        | Not Tested           | N/A             | N/A              | N/A               | N/A                |
