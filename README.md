# Parcel locker (Android, Kotlin)

Keeps a small on-device gallery of recipients: enrol someone once, then ask who is this for any photo.

Early and small. The flow works end to end in the sample, but expect rough edges.

## Run it

- [ ] `app/libs/` needs the FaceOnLive aar; it comes from https://github.com/FaceOnLive/Face-Recognition-SDK-Android.
- [ ] Licence: ask FaceOnLive for a key for your machine code, then set `face.license=` in `local.properties`.
- [ ] Android Studio Hedgehog or newer with JDK 17. Open the project and wait for the sync.
- [ ] Run it on a real arm64 phone. The emulator camera is not good enough for liveness.
- [ ] Enrol one person from a photo, then use *Who is this?* with a different photo of them.

## Before you use this for real

- [ ] Get consent and write down how long you keep each recipient's face
- [ ] Measure the threshold on your own devices and lighting (the numbers here are a first guess)
- [ ] Provide a path for people the camera fails; a face check should never be the only way in
- [ ] Remove `allowBackup`-style leaks: check where the gallery and logs end up on the device
- [ ] Re-test after every SDK update, and pin the aar version you ship
- [ ] Lockers are outdoors, so glare and rain decide your accuracy. Keep a PIN fallback for those days.

## Credits

The biometric part is the FaceOnLive on-device SDK (https://github.com/FaceOnLive/Face-Recognition-SDK-Android); this repo is the app around it.

This app only does the face. For a full ID verification flow, take a look at https://github.com/faceonlive/idv-agent.
