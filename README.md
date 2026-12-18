# Tallied

Tallied is a single Expo and React Native app for Android and iOS. This foundation displays a single placeholder screen.

## Windows setup

1. Install [Node.js 24 LTS](https://nodejs.org/en/download) and [Git for Windows](https://git-scm.com/install/windows). Open a fresh PowerShell window and check `node --version`, `npm.cmd --version`, and `git --version`.
2. In the project folder, run `npm.cmd install` for the first setup. Commit the generated `package-lock.json` with the source. Once that lockfile is available, use `npm.cmd ci` on a fresh checkout to install the same dependencies.
3. Run `npx.cmd expo install --check` to verify dependency compatibility, then `npm.cmd run typecheck`.

## Android smoke test

1. Install [Expo Go](https://expo.dev/go) for SDK 58. Connect the PC and Android phone to the same Wi-Fi.
2. Run `npm.cmd start` in the project folder. Open Expo Go and scan the QR code shown in PowerShell. Leave PowerShell running.
3. Verify that the Tallied screen appears, then reload and verify it again. If the phone cannot reach the PC, stop the server with Ctrl+C and try `npm.cmd start -- --tunnel`.

## iOS testing

- Preview with Expo Go on an iPhone when its SDK matches this project. Follow [Expo’s iOS device setup](https://docs.expo.dev/get-started/set-up-your-environment/) for sign-in and QR scanning.
- For native development builds, [Expo Build](https://docs.expo.dev/build/setup/) can build iOS in the cloud from Windows. Running an [iOS Simulator build](https://docs.expo.dev/build-reference/simulators/) requires a Mac with Xcode. A signed physical-device build through EAS or distribution through TestFlight and the App Store requires Apple Developer Program membership.

## Architecture and source control

Node.js 24 LTS and npm support development. Expo SDK 58 provides the shared Android and iOS runtime. The planned repository is a private `tallied` repo under the project owner's GitHub account.

Supabase Auth and PostgreSQL are planned for a later assignment. Database permissions must restrict access by group membership and delegated permissions. Entries must reference a tracker in the same group, and invite redemption must be validated on the server. Keep privileged keys out of the mobile app and repository.
