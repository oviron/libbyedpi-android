# Contributing to libbyedpi-android

Thank you for considering a contribution to `libbyedpi-android`! Please read [`README.md`](README.md) and [`MAINTENANCE.md`](MAINTENANCE.md) before making substantial changes.

## Developer Certificate of Origin (DCO)

Every commit **must** include a `Signed-off-by` trailer certifying the [Developer Certificate of Origin](https://developercertificate.org/):

```sh
git commit -s -m "Describe the observable behavior change"
```

Pull requests without DCO sign-off on all commits cannot be merged.

## Development Setup

- **JDK:** 17+ (Temurin recommended)
- **Android SDK:** `compileSdk 36`, `minSdk 21`
- **Android NDK:** `28.0.13004108` (pinned in `build.gradle.kts`)
- **CMake:** `3.22.1+`
- **Submodules:** Initialize the vendored `byedpi` submodule before building:

```sh
git submodule update --init --recursive
```

### Local Checks

```sh
# Build the release AAR (also runs scripts/validate-jni-keep.sh via preBuild)
./gradlew :assembleRelease --no-daemon

# C formatting and static analysis (wrapper files only)
clang-format --dry-run -Werror -style=file src/main/cpp/native-lib.c src/main/cpp/main.h
JNI_INC="$(dirname "$(find "$JAVA_HOME" -name jni.h | head -1)")"
JNI_OS=$([ "$(uname -s)" = "Darwin" ] && echo darwin || echo linux)
clang-tidy --config-file=.clang-tidy src/main/cpp/native-lib.c -- \
  -I"$JNI_INC" -I"$JNI_INC/$JNI_OS" -Isrc/main/cpp/byedpi \
  -D__ANDROID__ -DANDROID -D_GNU_SOURCE -std=c11

# Kotlin lint
detekt --input src/main/kotlin --build-upon-default-config --config detekt.yml
```

## Coding Conventions

- **English everywhere:** Source code, comments, documentation, commit messages, and PRs must be in English.
- **Keep upstream vendoring clean:** Do not patch files inside `src/main/cpp/byedpi/` directly. Changes to `byedpi` belong upstream (`hufrea/byedpi`) or in the JNI wrapper (`src/main/cpp/native-lib.c`).
- **JNI keep rules:** Any new or renamed JNI symbol in `src/main/cpp/native-lib.c` must be reflected in `consumer-rules.pro` (`scripts/validate-jni-keep.sh` enforces this).
- **Reproducible native builds:** Preserve the `-ffile-prefix-map`, `-fdebug-prefix-map`, and `-Wl,--build-id=none` flags in `build.gradle.kts`.

## CI Pipeline

Every PR runs `.github/workflows/ci.yml`:

1. `secrets-scan` — scans full git history with `gitleaks`
2. `c-format` — verifies `clang-format` on `src/main/cpp/native-lib.c` and `src/main/cpp/main.h`
3. `c-lint` — runs `clang-tidy` on `src/main/cpp/native-lib.c`
4. `kotlin-lint` — runs `detekt` on `src/main/kotlin`
5. `build` — builds the release `.aar` with `./gradlew :assembleRelease --no-daemon`

## Pull Request Checklist

- [ ] All commits signed off with `git commit -s` (DCO)
- [ ] `./gradlew :assembleRelease --no-daemon` passes locally (or verified in CI)
- [ ] `clang-format`, `clang-tidy`, and `detekt` checks pass
- [ ] `CHANGELOG.md` and `README.md` updated if public behavior or versions changed
