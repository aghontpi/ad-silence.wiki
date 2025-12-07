# Mute Behavior Settings

AdSilence gives you two ways to silence ads, you can choose the best balance between effectiveness and avoiding side effects.

## 1. Mute Media Only (Default)
This is the recommended setting. When an ad is detected, AdSilence lowers the volume of the **Music Stream** (`STREAM_MUSIC`) to zero.

- **What it mutes:** Music, games, and other media audio.
- **What stays on:** Ringtones, alarms, and notifications.
- **Pros:** Less intrusive; doesn't miss important calls or alarms.
- **Cons:** On some devices/apps, ad audio might be routed through a different stream or might not be fully silenced if the system handles streams uniquely.

## 2. Mute Entire Device
This mode is more aggressive. It attempts to mute the master volume of the device, which may affect other streams depending on your Android version and device manufacturer customization.

- **What it mutes:** Potentially everything, including ringtones and system sounds, depending on the OS implementation.
- **Behavior:**
    - **Android 6.0 (Marshmallow) and newer:** Uses `ADJUST_MUTE` on the global mix context. This often silences the Ringer/Notification streams as well.
    - **Older Android versions:** Fallback to Mute Media Only (due to API limitations).
- **Pros:** Maximum silence. Useful if "Mute Media Only" isn't stopping the ad audio on your specific device.
- **Cons:** You might miss incoming calls, messages, or alarms while an ad is playing (though AdSilence attempts to unmute immediately after).


See Android Documentation: [AudioManager.adjustVolume](https://developer.android.com/reference/android/media/AudioManager#adjustVolume(int,%20int))