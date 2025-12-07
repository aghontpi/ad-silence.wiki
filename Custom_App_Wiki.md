# Adding a Custom App

The **Custom App** feature allows you to extend AdSilence's ad-muting functionality to apps that are not natively supported. By providing the app's package name and a list of keywords to watch for, AdSilence can detect and mute ads in almost any audio application.

<img width="320" height="auto" alt="add-edit-apps-screen" src="https://github.com/user-attachments/assets/d59b3d6d-545f-4016-8672-a9e63ffa7eb1" />


## How to Add a Custom App

1. Open **AdSilence**.
2. Tap on **Select Apps**.
3. Scroll down to the bottom and tap **Add Custom App**.

## Configuration Fields

You will be presented with three fields. Here is how to fill them out:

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
*   **Example:** `Advertisement, Sponsored, Buy Now, ...`

## Example Configuration

### AccuRadio
If you wanted to silence ads for AccuRadio:

*   **App Name:** `AccuRadio`
*   **Package Name:** `com.slipstream.accuradio`
*   **Keywords:** `Music will resume`

### Spotify
If you wanted to silence ads for Spotify:

*   **App Name:** `Spotify`
*   **Package Name:** `com.spotify.music`
*   **Keywords:** `Advertisement, Spotify, ...`
