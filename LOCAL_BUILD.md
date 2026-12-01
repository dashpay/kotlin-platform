# Local Maven 5.1.0 build

This branch publishes `org.dashj.platform` artifacts at version `5.1.0`.
It uses upstream Platform `v5.1.0-rc.1` with the Ferment/JNI integration at
`fd070437d4cb6edd9213ec78b75e2d55fc27a4bc` in the sibling `../platform`
worktree. The Rust crate versions remain `5.1.0-rc.1` to identify their source.
This revision repairs the contested-resource JNI value type and ownership path found in D-54S5-01.

The `update-5.1` PR uses this same source and Maven version.
This local build is not based on a final upstream `v5.1.0` tag.

Run with Java 17 and the repository's Android toolchain:

```bash
./gradlew :dash-sdk-java:publishToMavenLocal :dpp:publishToMavenLocal :dash-sdk-android:publishToMavenLocal --offline -PskipSigning -PskipDetekt
```
