# Local-only macOS build

This fork adds a local-only macOS arm64 build of [Peekaboo](https://github.com/Emanuele-web04/Peekaboo) by Emanuele Di Pietro. The original project and this fork remain under the MIT License; see [LICENSE](LICENSE).

The upstream project is designed for Mac + iPhone sync through CloudKit. This branch intentionally changes that contract for a personal, local-only build:

- No iCloud, CloudKit, or APNs entitlements in the Local configuration.
- The Local configuration uses bundle ID `com.raiinn.Peekaboo.local`.
- Local builds use the local SwiftData store and skip CloudKit initialization.
- Remote-notification registration is compiled out.
- Completed-task cleanup is disabled, so historical tasks are retained.
- The MCP server is unchanged, including its loopback-only listener and bearer-token check. Its Keychain service is isolated under `com.raiinn.Peekaboo.local.agent-access`.
- The UI shows a local-only status instead of iCloud sync state.
- The app is built with an ad-hoc signature and is not notarized.

This branch is not intended for App Store/TestFlight distribution. The upstream `AGENTS.md` and `claude.md` CloudKit live-sync contract describe the original product; it is deliberately not followed on this local-only branch.

## Build

The workflow is [.github/workflows/build-local.yml](.github/workflows/build-local.yml). It uses the standard GitHub-hosted `macos-26` arm64 runner (free for public repositories; no larger/paid runner, no secrets) and produces:

- `Peekaboo-local-arm64.zip` — zipped `Peekaboo.app`
- `Peekaboo-local-arm64.zip.sha256`
- `arch.txt`, `codesign.txt`, `entitlements.plist`, `build-info.txt`

Run it from the Actions tab or push to `local-only-build`. Download the artifact and unzip it.

The app is ad-hoc signed, so Gatekeeper may prompt on first launch. Remove the quarantine attribute only if you trust the downloaded artifact:

```sh
xattr -dr com.apple.quarantine /path/to/Peekaboo.app
```

## Local verification

After launching, enable **Agent access** in settings to start the local MCP server at `http://127.0.0.1:7335/mcp`. The bearer token is generated locally and stored in the macOS Keychain; it is never committed to this repository.

Local task data is stored in the app's sandbox container. Because iCloud sync is disabled, back it up manually if needed.

If the Xcode project is regenerated with `Scripts/generate_project.rb`, re-apply the Local configuration changes; the generator is upstream's source of truth and does not know about this fork's local-only settings.
