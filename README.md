# OmniDev — DevGate

Android app that acts as a unified developer gateway. The in-app name is **DevGate**. It routes chat and related developer tasks across several AI providers and keeps local history in a Room database.

Providers implemented under `app/src/main/java/com/example/devgate/data/api/`:

- **Gemini** — Google Gemini API (API key)
- **Vertex AI** — Google Cloud Vertex AI
- **Claude** — Anthropic Claude
- **Ollama** — local LLM HTTP API
- **Hermes** — bridge client toward a vertex_orchestrator-style backend (CrewAI + AutoGen + Aider)

Navigation: the bottom bar covers dashboard, Git, Gemini CLI, Vertex, Claude, Ollama, Hermes, Jules, and settings. **Gemma** and **Spark** open from the dashboard. Vertex, Claude, Ollama, and Hermes share the provider chat UI (`ProviderScreen`). Screen sources live under `app/src/main/java/com/example/devgate/ui/screens/`.

## Quick start

1. Install [Android Studio](https://developer.android.com/studio) with **JDK 17+** and the **Android SDK** (the app targets API 36; install the matching platform in SDK Manager). Running the unit tests needs **JDK 21**: Robolectric runs them against SDK 36, and CI uses Java 21 for every job.
2. Open this repository as a Gradle project (`settings.gradle.kts` and the `app/` module).
3. Copy `.env.example` to `.env` and set `GEMINI_API_KEY` if you want the key packaged into the APK at build time. Leave the variable commented in `.env.example` (or omit it from `.env`) if you prefer to enter Gemini credentials only in the in-app settings screen.
4. Debug builds sign with `debug.keystore` at the repository root (see `app/build.gradle.kts`). That file is gitignored. Android Studio usually creates it on first debug build. From a shell, generate one the same way CI does before building:

   ```bash
   keytool -genkeypair -v -keystore debug.keystore -storepass android \
     -alias androiddebugkey -keypass android -keyalg RSA -keysize 2048 \
     -validity 10000 -dname "CN=Android Debug,O=Android,C=US"
   ```

   (`android` is the standard public Android debug-keystore password, not a secret.)
5. Build a debug APK:
   - **Android Studio:** *Build → Build Bundle(s) / APK(s) → Build APK(s)*, or
   - **Command line:** this repo does **not** commit a Gradle wrapper (`gradlew`). Install **Gradle 9.3.1+** (required by Android Gradle Plugin 9.1.x in `gradle/libs.versions.toml`), then from the repo root:

   ```bash
   gradle assembleDebug
   ```

## Configuration

### Build-time (`.env` / Secrets Gradle Plugin)

| Name | Purpose |
| --- | --- |
| `GEMINI_API_KEY` | Optional Gemini key injected into `BuildConfig` at compile time. Documented in `.env.example`. Do not commit the real value. |

The Secrets plugin reads `.env` with defaults from `.env.example` (`app/build.gradle.kts`).

### In-app settings (names only — set values in the app, not in git)

| Setting | Purpose |
| --- | --- |
| `geminiApiKey` | Gemini API key when not supplied via build-time secrets |
| `vertexProjectId`, `vertexAccessToken`, `vertexLocation` | Google Cloud Vertex AI |
| `claudeApiKey` | Anthropic Claude |
| `ollamaBaseUrl`, `ollamaModel` | Local Ollama server (default base URL targets the Android emulator at `10.0.2.2`) |
| `hermesBackendUrl`, `hermesApiKey` | Hermes / orchestrator backend |

### Release signing (optional; CI or local release builds)

| Name | Purpose |
| --- | --- |
| `KEYSTORE_PATH` | Path to the upload keystore (defaults to `my-upload-key.jks` in the repo root) |
| `STORE_PASSWORD` | Keystore password |
| `KEY_PASSWORD` | Key password |

`app/src/main/res/xml/network_security_config.xml` allows cleartext HTTP to localhost, the emulator bridge (`10.0.2.2`), and private LAN ranges for Ollama and Hermes. Do not point those URLs at production hosts over cleartext.

## Project layout

```
app/src/main/java/com/example/devgate/
  data/api/           Provider clients and ProviderRouter
  data/local/         Room database, DAO, entities
  data/models/        Shared data models
  repository/         DevGateRepository
  ui/screens/         Compose screens
  ui/components/      Shared UI
  ui/viewmodel/       DevGateViewModel
app/src/main/java/com/example/ui/theme/
app/src/main/res/     Android resources
.github/workflows/    CI (see below)
.env.example          Environment variable template
```

Architecture is MVVM: `DevGateViewModel` + `DevGateRepository`. `ProviderRouter` dispatches chat requests across the five API providers. Room stores git repos, commits, snippets, CLI history, Jules tasks and steps, and provider chat history.

## Usage

- Run from Android Studio or install the APK from `app/build/outputs/apk/debug/` after a debug build.
- Open **Config** (settings) and fill in the providers you use before sending chat.
- For Ollama or Hermes, run the backend on a host and URL the device or emulator can reach (often `10.0.2.2` from an emulator).

## Contributing and testing

**DevGate CI/CD** (`.github/workflows/ci-cd.yml`) on pushes and pull requests to `main` runs lint, unit tests (`testDebugUnitTest`), a debug APK build, a Trivy filesystem scan, and a license file check. Since PR #1 it installs Gradle 9.3.1 with `gradle/actions/setup-gradle` and calls system `gradle` (no wrapper), runs on Java 21, and generates `debug.keystore` before the debug build, so CI now matches the local commands below.

The old **App Pipeline** caller (`.github/workflows/pipeline.yml`), which tried to reuse workflows from the private `central-actions` repo, was removed in PR #7. The remaining workflows are `ci-cd.yml`, `copilot-setup-steps.yml`, and `monthly-release.yml`.

With a system Gradle install (same as the quick start), typical local checks:

```bash
gradle lint
gradle testDebugUnitTest
gradle assembleDebug
```

Open a pull request against `main`. Do not commit `.env`, API keys, or keystore files.

## License

Proprietary — all rights reserved. See [LICENSE](LICENSE).
