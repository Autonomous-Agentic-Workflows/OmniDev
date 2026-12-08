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

1. Install [Android Studio](https://developer.android.com/studio) with **JDK 17+** and the **Android SDK** (the app targets API 36; install the matching platform in SDK Manager).
2. Open this repository as a Gradle project (`settings.gradle.kts` and the `app/` module).
3. Copy `.env.example` to `.env` and set `GEMINI_API_KEY` if you want the key packaged into the APK at build time. Leave the variable commented in `.env.example` (or omit it from `.env`) if you prefer to enter Gemini credentials only in the in-app settings screen.
4. Debug builds sign with `debug.keystore` at the repository root (see `app/build.gradle.kts`). That file is gitignored. Android Studio usually creates it on first debug build; from a shell you can generate one with `keytool` before building.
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

**DevGate CI/CD** (`.github/workflows/ci-cd.yml`) on pushes and pull requests to `main` runs lint, unit tests (`testDebugUnitTest`), a debug APK build, a Trivy filesystem scan, and a license file check. Those jobs invoke `./gradlew`; the wrapper is not committed on `main`, so CI may not match a local `gradle` workflow until the wrapper is added or workflows are updated.

A separate **App Pipeline** workflow (`.github/workflows/pipeline.yml`) calls reusable workflows in the private `Autonomous-Agentic-Workflows/central-actions` repository. That caller often fails on this **public** repo because GitHub does not allow public repositories to reuse workflows from a private repo.

With a system Gradle install (same as the quick start), typical local checks:

```bash
gradle lint
gradle testDebugUnitTest
gradle assembleDebug
```

Open a pull request against `main`. Do not commit `.env`, API keys, or keystore files.

## License

Proprietary — all rights reserved. See [LICENSE](LICENSE).