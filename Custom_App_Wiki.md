# Adding a Custom App

The **Custom App** feature allows you to extend AdSilence's ad-muting functionality to apps that are not natively supported. By providing the app's package name and a list of keywords to watch for, AdSilence can detect and mute ads in almost any audio application.

<img width="300" height="auto" alt="Screenshot_20251216-232430" src="https://github.com/user-attachments/assets/19f5d32d-925e-48f9-b169-1115bd2cf621" />


## How to Add a Custom App

1. Open **AdSilence**.
2. Grant notification access when asked. If Android does not allow it, see [Unable to grant notification permission](Restricted-Setting-or-Unable-to-grant-notification-permission).
3. Tap on **Select Apps**.
4. Scroll down to the bottom and tap **Add Custom App**.

## Configuration Fields

You will be presented with four fields. Here is how to fill them out:

### 1. App Name
*   **What it is:** A friendly name for the app (e.g., "My Radio App").
*   **What to put:** You can enter any name you like. This is only used for your reference in the list.

### 2. Package Name

*   **What it is:** The unique system identifier for the Android application (e.g., `com.spotify.music`).
*   **How to find it:**
    *   **Method A (App Info Settings - Recommended):**
        1. Go to your Android device's **Settings**.
        2. Navigate to **Apps** (or "Apps & notifications" / "Applications").
        3. Find and tap on the specific app you want to add (e.g., Spotify).
        4. In the App Info screen, you will typically find the package name listed, often under a section like "Advanced" or just directly below the app name. It might also be visible in the top bar of the App Info screen in some Android versions. 
         <img src="https://github.com/user-attachments/assets/24093bff-9ee5-48aa-84c9-669fbf0f3ba0" width="300" />
    *   **Method B (Play Store URL):**
        1. Search for the app on the Google Play Store website.
        2. Look at the URL in the address bar.
        3. The package name is the text following `id=`.
        *   *Example:* `https://play.google.com/store/apps/details?id=com.example.radio` -> Package Name is **`com.example.radio`**

### 3. Keywords

*   **Important Note:** If you are experiencing issues with ad detection for a pre-configured app (like Spotify or AccuRadio), you can create a Custom App entry for it. This allows you to specify additional or alternative keywords for detection. Your custom keywords will be checked first, and if no ad is detected, AdSilence will then fall back to checking the app's default pre-configured keywords.
*   **What it is:** A list of words or phrases that appear in the app's notification *specifically* when an ad is playing.
*   **How to find them:**
    1. Open the target app and wait for an ad to play.
    2. Pull down your notification shade and inspect the app's notification.
    3. Look for unique text that indicates an ad (e.g., "Advertisement", "Sponsored", "Commercial").
*   **Format:**
    *   Enter keywords separated by commas.
    *   The check is **case-insensitive** (e.g., "advertisement" will match "Advertisement").
    *   AdSilence checks if the notification's Title, Text, or Subtext *contains* any of these keywords.
*   **Example:** `Advertisement, Sponsored, Buy Now`
*   **Special Keyword:**
    *   **`allow-keyword-empty`**: Use this keyword if the app displays an ad notification that has *no text* (empty Title, Text, and Subtext). AdSilence will mute the audio if it detects a notification from the app where all text fields are empty.
        *   *Example:* This is used for apps like **Deezer** (see [Issue #325](https://github.com/aghontpi/ad-silence/issues/325)).

### 4. Unmute Delay (ms)

*   **What it is:** A delay (in milliseconds) to wait before unmuting the audio after an ad finishes.
*   **Why use it:** Some apps might have a slight delay or "flicker" between the ad notification disappearing and the actual content resuming. If you hear the last split-second of an ad, increasing this value can help silence it.
*   **Default:** `0` (Instant unmute).
*   **Recommended:** Start with `0`. If you hear ad leakage at the end, try `500` (0.5 seconds).

## Example Configuration

### AccuRadio

If you wanted to silence ads for AccuRadio:
*   **App Name:** `AccuRadio`
*   **Package Name:** `com.slipstream.accuradio`
*   **Keywords:** `Music will resume`
*   **Unmute Delay:** `0`

### Spotify

If you wanted to silence ads for Spotify:
*   **App Name:** `Spotify`
*   **Package Name:** `com.spotify.music`
*   **Keywords:** `Advertisement, Spotify`
*   **Unmute Delay:** `280`
