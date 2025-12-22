# Mute Behavior Settings
AdSilence gives you flexible ways to silence ads, allowing you to choose the best balance between effectiveness and avoiding side effects.

<img width="360" height="auto" alt="" src="https://github.com/user-attachments/assets/c4c70553-1db2-40b9-8a9a-0ca3b7e06993" />


## 1.Mute Entire Device

Off - Mute Media Only (Default)
This is the recommended setting. When an ad is detected, AdSilence lowers the volume of the **Music Stream** (`STREAM_MUSIC`) to zero.
- **What it mutes:** Music, games, and other media audio.
- **What stays on:** Ringtones, alarms, and notifications.
- **Testing:** We tested this with Discord. While a Discord call was active on the device, a music app playing in the background started an ad. AdSilence successfully muted **only** the ad, leaving the Discord call audio perfectly clear.
- **Why use this?** This is the best default. It targets just the music stream, so you don't miss alarms or phone calls while an ad is being silenced.

On - Mute Entire Device
This mode is more aggressive. It attempts to mute the master volume of the device, which may affect other streams depending on your Android version and device manufacturer customization.
- **What it mutes:** Potentially everything, including ringtones and system sounds, depending on the OS implementation.
- **Behavior:**
    - **Android 6.0 (Marshmallow) and newer:** Uses `ADJUST_MUTE` on the global mix context. This often silences the Ringer/Notification streams as well.
    - **Older Android versions:** Fallback to Mute Media Only (due to API limitations).
- **Why use this?** Use this if the default mode isn't working for you. Some devices route ads differently, and this "nuclear option" ensures silence by muting everything. Just be aware you might miss a notification sound while an ad is playing.
See Android Documentation: [AudioManager.adjustVolume](https://developer.android.com/reference/android/media/AudioManager#adjustVolume(int,%20int))

## 2. Force Mute (Don't check existing mute)
This advanced setting controls the safety check AdSilence performs before muting.
- **Enabled (Default):** AdSilence will execute the mute action immediately when an ad is detected, ignoring the current volume state of the device.
    - **Note:** Because this mode ignores the current state, if you manually unmute the device while an ad is playing, AdSilence will **mute it again** as soon as the ad notification updates or is re-detected.
- **Disabled:** AdSilence will first check if the music stream is *already* muted. If the system reports that the volume is already zero, AdSilence will skip the mute action to avoid redundancy.
- **Why use this?** Keep this **Enabled** if you find that ads are occasionally leaking through (sometimes the system incorrectly reports the volume as "muted"). Disable it only if you prefer the app to be strictly passive when the volume is already zero.