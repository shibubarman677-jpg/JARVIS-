# JARVIS — Phone-only cloud build pack

This pack includes a starter Android app and a GitHub Actions workflow that builds a debug APK in the cloud.

## Build from your Nothing Phone (3a)
1. Download and unzip this project.
2. In Chrome, open https://github.com and sign in or create an account.
3. Create a new repository named `jarvis-android` (Public or Private).
4. Choose **Add file → Upload files** and upload the contents of this unzipped folder, including the hidden `.github` folder. If mobile upload hides dot-folders, use GitHub's web editor to create `.github/workflows/build-apk.yml` and paste the workflow file content.
5. Commit the files to the `main` branch.
6. Open the repository's **Actions** tab. Select **Build JARVIS APK**, then **Run workflow** if it did not start automatically.
7. Wait for the run to finish. Open the completed run and download the `JARVIS-debug-APK` artifact.
8. Extract the downloaded artifact ZIP and install the APK. Android may ask you to allow installs from that browser/files app.

## Current app limitations
This starter is tap-to-speak, not always-listening. It has basic voice commands, but no connected AI model or Hey JARVIS wake-word yet. The cloud workflow builds the current starter APK; it does not magically add those features.
