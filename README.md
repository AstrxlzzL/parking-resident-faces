# Resident parking: enrol and identify

Keeps a small on-device gallery of residents: enrol someone once, then ask who is this for any photo.

Sample-quality code written against the SDK's Kotlin reference. Pin the aar build you use.

## Recipes

### 1. Run it

- [ ] Grab `facerecognitionsdk.aar` from https://github.com/FaceOnLive/Face-Recognition-SDK-Android and drop it in `app/libs/`.
- [ ] Copy `local.properties.example` to `local.properties` and set `face.license`. Licences are issued against a machine code (see `FaceSdk.machineCode`).
- [ ] Android Studio Hedgehog or newer with JDK 17. Open the project and wait for the sync.
- [ ] Plug in an arm64 phone and run the `app` configuration.
- [ ] Enrol one person from a photo, then use *Who is this?* with a different photo of them.

### 2. Change the threshold

Edit `Policy.kt`. The match limit is 0.82 and liveness is 0.55. Move them in small steps and re-test with the same photos each time.

### 3. Adapt it to your own resident flow

Residents confirm themselves at a barrier kiosk when plate reading alone is not enough. Change the strings and the decision callback; the engine calls stay the same. A kiosk in a driveway means headlights and rain on the lens. Shield the camera and add a light.

### 4. Hook it up to something

The decision comes back as plain Kotlin, so wiring it to a door, a server or another screen is a few lines. For a complete verification service with documents, see https://github.com/faceonlive/idv-agent.

## Credit

Built on the on-device FaceOnLive SDK ([Android SDK](https://github.com/FaceOnLive/Face-Recognition-SDK-Android), [liveness SDK](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Android)). Nothing is uploaded for the check itself.
