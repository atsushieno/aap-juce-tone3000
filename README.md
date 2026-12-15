# aap-juce-tone3000: TONE3000 plugin on Android

It is a port of [tone-3000/tone3000-plugin](https://github.com/tone-3000/tone3000-plugin) to [Audio Plugins for Android](https://github.com/atsushieno/aap-core) using [aap-juce](https://github.com/atsushieno/aap-juce).

## Build

```
git submodule update --init --recursive
./gradlew build
```

(`gradlew.bat build` on Windows.) The shared aap-juce preparation task
(`prepareAapJuce`) applies `aap-juce-support.patch` to `external/tone3000-plugin`,
fetches JUCE 9.0.7 into the CPM cache (`~/.cache/CPM/tone3000`), patches it for
Android, links it at `external/tone3000-plugin/libs/juce`, and stages the
launcher icon, all before native configuration, Java compilation and lint.

Gradle refers to `src/main/cpp/CMakeLists.txt` through the source-directory
symlink to `external/tone3000-plugin`, which accommodates Android Studio's
CMake path-resolution limits.

## Porting notes

- JUCE 9.0.7 (the version upstream pins) uses aap-juce's predefined 9.0.7
  patch set. Its embedded-Java option is unavailable, which this port does not
  need. The set includes the `post-data` fix: JUCE's Android `WebInputStream`
  otherwise drops a `withPOSTData()` body while still sending its
  `Content-length`, so Android fails the request before sending it. That broke
  every TONE3000 request with a body, starting with the sign-in token exchange
  (`token_exchange_failed`). It also includes the `read-eof` fix: that stream
  returned Java's -1 at the end instead of 0, so JUCE 9's
  `InputStream::read (void*, size_t)` dropped the last partial block of every
  download ("Download failed" for tone models).
- The port's TONE3000 publishable key (not a secret: it ships in the binary)
  is set in `aap-juce-support.patch`. A `T3K_PUBLISHABLE_KEY` environment
  variable at build time overrides it.
- Only the `Standalone` format is built on Android; AAP loads it through
  `GetJuceAAPFactoryStandalone`.
- Upstream patches JUCE sources in place at configure time. Those edits still
  run on Android, except the one to `juce_audio_plugin_client_Standalone.cpp`
  (desktop settings-file location), which aap-juce also patches and verifies.
- Desktop-only dependencies are skipped on Android: static FreeType,
  GoogleTest and the test/tools targets, X11, curl and JACK. JUCE uses the
  Android HTTP stack for the TONE3000 API and downloads.
- NAM is linked with `--whole-archive` on Android too, as on Linux, so its
  self-registering model parsers are kept.
- Forwarding Space/Enter to the host is a no-op on Android (the host is in
  another process).

## Licenses

The TONE3000 plugin is distributed under the MIT license.

aap-juce-tone3000 is distributed under the AGPLv3 license.
