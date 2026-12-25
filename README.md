# NEXORA Android project

NEXORA is a glass-style utility toolbox packaged as an Android APK with Capacitor.

## Included tools
- Calculator
- Unit converter (length, weight, temperature)
- Stopwatch
- Notes saved on this device
- Device and browser information
- Battery and network status

## Build an APK using GitHub (phone-friendly)
1. Create a **public** GitHub repository, for example `nexora`.
2. Upload the entire contents of this ZIP (not the ZIP itself) to the repository root.
3. Open the **Actions** tab.
4. If prompted, enable GitHub Actions.
5. Choose **Build NEXORA Android APK** and tap **Run workflow**.
6. Wait for the workflow to finish successfully.
7. Open the completed run and download the `NEXORA-debug-APK` artifact.
8. Extract the artifact ZIP and install the APK on your Android phone.

The APK is an unsigned debug build intended for testing. Android may ask you to allow installation from the browser or file manager you used. Only install APKs you built from your own repository.

## Notes
- This project does not require a paid API.
- Notes are stored locally in the app's WebView storage.
- Device information is limited to what Android WebView exposes to web content.
- Features that require special hardware or privileged Android permissions are intentionally not faked.
