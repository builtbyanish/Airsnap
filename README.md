# AirTune — Wave. Flip. Play.

AirTune started with a small frustration: my phone was lagging when I just wanted to change a song. So I began building an Android app that lets you control music with simple phone gestures instead of reaching for the screen.

It controls the currently active Android music app using only the proximity and accelerometer sensors. No camera, microphone, storage, or location permission is required. AirTune is currently under development.

- **Wave** your hand over the proximity sensor to preview the live state.
- **Flip** the phone face-up for the next track, face-down for the previous track.
- **Play** / pause with two quick shakes of the phone.

## First launch

When you open AirTune for the first time, it walks you through a quick three-step tutorial. You'll be asked to test:

1. **Flip face-up** — AirTune confirms it can detect the orientation change.
2. **Flip face-down** — AirTune confirms the opposite orientation.
3. **Shake twice** — AirTune confirms it can detect a play/pause shake.

Once each gesture is detected, the corresponding step lights up green and you can move on. You can also skip the tutorial — your choice is remembered in `airtune_prefs`.

## Build and install

1. Open this folder in Android Studio (latest stable).
2. Let Gradle download the Android dependencies.
3. Connect the Samsung M21 with USB debugging enabled, choose it as the target, and press **Run**.
4. Tap **Enable music-app controls** and enable AirTune under Android's *Notification access* settings.
5. Start playing music in the desired app, optionally test the top sensor, then tap **Start hands-free control**.

## Sensor test

The M21 proximity sensor is a binary near/far sensor, so calibration is not needed. Tap **Test top proximity sensor** and hover your palm over the small top sensor. The app will show **NEAR** when it detects your palm and **AWAY** when you lift it. A live green-on-black visualizer reacts to hand hovers and motion.

## Important hardware note

The M21's proximity sensor only reports near/far, so it cannot tell which horizontal direction a hand is moving or the exact distance to a palm. It is visual-only in this version and never controls music. Turning the phone face-down changes to the previous track; turning it face-up changes to the next track. Two deliberate shakes toggle play/pause. The live meter shows near/away state while the app is open. The background service remains active while the music app is open.

Android allows universal playback controls only for apps that publish an active media session. Spotify, YouTube Music, JioSaavn and most music players do. The normal YouTube app can respond while it has an active media notification, but background playback depends on the user's YouTube account/app capabilities. Notification access is necessary solely to identify the active media session and send the play/pause/next/previous commands.
