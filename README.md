# Exam proctor ID: audit trail

Logs every decision for the candidates to an append-only file, with no images, and can purge by age.

Usable as a starting point; not hardened for production.

## Recipes

### 1. Run it

- **SDK:** The SDK is not in this repo. Get it from FaceOnLive (https://github.com/FaceOnLive/Face-Recognition-SDK-Android) and put the aar in `app/libs/`.
- **Licence:** Request a licence with your device's machine code (`FaceSdk.machineCode(context)`), then add `face.license=...` to `local.properties`.
- **Build:** Sync Gradle in Android Studio (JDK 17).
- **Device:** Run it on a real arm64 phone. The emulator camera is not good enough for liveness.
- **Try it:** Identify a few photos, then watch the history fill. *Purge* removes old entries.

### 2. Change the threshold

Edit `Policy.kt`. The match limit is 0.82 and liveness is 0.55. Move them in small steps and re-test with the same photos each time.

### 3. Adapt it to your own candidate flow

Invigilators check each candidate against their registration photo on the way into the hall. Change the strings and the decision callback; the engine calls stay the same. Queues build up fast at doors. Keep the frame gap short and show a clear pass or fail so nobody has to read the screen.

### 4. Hook it up to something

The decision comes back as plain Kotlin, so wiring it to a door, a server or another screen is a few lines. For a complete verification service with documents, see https://github.com/faceonlive/idv-agent.

## Credit

Face matching and liveness come from the FaceOnLive Android SDK, so the images never leave the phone: [Face-Recognition-SDK-Android](https://github.com/FaceOnLive/Face-Recognition-SDK-Android).
