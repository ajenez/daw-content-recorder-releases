# DAW Content Recorder

A free Mac app for making vertical (9:16) Instagram, TikTok and YouTube Shorts videos while you make music in Logic Pro. It records your Logic window and Logic's audio (captured digitally, so it's clean), plus your camera and mic, with a live vertical preview: Logic on top, you below. When you stop, it cuts clips and writes captions for you. Then you trim, reframe and export a 1080×1920 MP4. Everything runs on your Mac; nothing is uploaded anywhere.

## ⬇️ Download

**[Download DAW Content Recorder (zip)](https://github.com/ajenez/daw-content-recorder-releases/releases/latest/download/DAWContentRecorder.zip)**

Requires macOS 14 Sonoma or later, on Apple silicon or Intel. The app tells you when a new version is out.

## Install

1. Open the downloaded **DAWContentRecorder.zip** to unzip it. (Safari usually does this for you.)
2. Drag **DAW Content Recorder** into your **Applications** folder.
3. Double-click it. macOS asks if you're sure you want to open an app downloaded from the internet. Click **Open**. (It's signed and notarized by Apple.)
4. Allow **Camera** and **Microphone** when asked.
5. For **Screen & System Audio Recording**, macOS sends you to System Settings. Turn on DAW Content Recorder there, then **quit and reopen** the app (macOS requires this).

## Set up Logic

Record-arm a track with your mic and turn on **input monitoring**, so Logic's audio has your voice in it. The app then uses Logic's audio for the video, so your voice isn't doubled. It still records the mic separately, but only to write captions and find clips. If you'd rather talk only into the mic, turn off **My voice comes through Logic** in the Record tab.

## Using it

1. Open Logic Pro and DAW Content Recorder. Your Logic window is picked automatically. Click the **top half** of the preview to pick a different window or drag out a region.
2. Click the **bottom half** to pick your camera and mic. With a 2-input interface (like a Scarlett 2i2), leave **Mic input** on **Auto**.
3. Press **Record Take** (⇧⌘R).
   - When you click into Logic, the app shrinks to a small floating widget with **Pause**, **Mark** ⭐ and **Stop**. Drag it anywhere. It never shows up in your video.
   - Hit **Mark** right after something good happens and you'll get a clip around that moment.
4. Stop, and clips and captions are made for you in the background.
5. Open the **Library** tab:
   - Pick a clip on the right (**Your mark**, **Wait for it**, **Beat build**, **Talk**, **Vibe**). **Remake Clips** picks different moments.
   - **Captions** burns in what you say. Fix misheard words under **Edit captions…**.
   - **Preview as** Instagram, TikTok or YouTube shows that app's buttons over your video, so you can see what they'll cover.
   - **Export** (⌘E) saves a 1080×1920 MP4 next to the take.

Takes are saved in `Movies/DAW Content Recorder` (change it under **Takes › Change…**). To delete takes, select them in the Library and press Delete. They go to the Trash.
