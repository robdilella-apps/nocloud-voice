# NoCloud Voice 0.3.2: new app icon

On-device voice typing for Android phones, now with its own app icon. Dictation works the same as in 0.3.1.

**Download:** `NoCloud-Voice-0.3.2.apk` (below, under Assets)
**SHA-256:** `a5abf9bda2340752b81b7da927fbc2cc3bbafac1715cbb6c1249ff6a43ee28c6`
**Signing:** debug-signed, same key and package as 0.3.1, so it installs over 0.3.1 as an update and keeps your settings, dictionary, and model. Android will warn you before installing; that's expected for sideloaded apps.

### What's new
- **New app icon:** the NoCloud wave, a crossed-out cloud with a sound wave. It also supports Android's themed icons.

**Still on 0.3.0?** Please update. First-time model downloads fail on 0.3.0; that was fixed in 0.3.1, and 0.3.2 includes the fix.

### Phones
Made for any Android phone running Android 10 or newer with a 64-bit ARM (arm64-v8a) processor. Developed and tested on a Google Pixel. Please report which phones work: https://github.com/robdilella-apps/nocloud-voice/issues

### Known limitations
- The bubble doesn't start by itself after a reboot on Android 14+. Open the app and tap Start.
- Some password, banking, and web fields refuse typed or pasted text. The text is put on your clipboard instead.
- If you see two bubbles, the faded one is Android's accessibility shortcut. Turn it off in Settings > Accessibility > NoCloud Voice floating button > shortcut.
- English only.

Full install steps are in the README.
