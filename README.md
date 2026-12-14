# DAW Content Recorder

A free Mac app for making vertical (9:16) Instagram, TikTok and YouTube Shorts videos while you make music in Logic Pro. It records Logic (plugin windows and the on-screen keyboard included) and Logic's audio (captured digitally, so it's clean), plus your camera and mic, with a live vertical preview: Logic on top, you below. Nothing else on your screen shows up, notifications included. When you stop, it cuts clips and writes captions for you. Then you edit on a timeline that snaps to your beat, and export a 1080×1920 MP4. Everything runs on your Mac; nothing is uploaded anywhere.

## ⬇️ Download

**[Download DAW Content Recorder](https://github.com/ajenez/daw-content-recorder-releases/releases/latest/download/DAWContentRecorder.dmg)**

Requires macOS 14 Sonoma or later, on Apple silicon or Intel. The app tells you when a new version is out.

## Install

1. Open the downloaded **DAWContentRecorder.dmg**. A window opens.
2. Drag **DAW Content Recorder** onto the **Applications** folder next to it.
3. Open the app from **Applications**. macOS asks if you're sure you want to open an app downloaded from the internet. Click **Open**. (It's signed and notarized by Apple.)
4. Allow **Camera** and **Microphone** when asked.
5. For **Screen & System Audio Recording**, macOS sends you to System Settings. Turn on DAW Content Recorder there, then **quit and reopen** the app (macOS requires this).

To update, do the same with the new version and click **Replace** when asked.

## Set up Logic

Record-arm a track with your mic and turn on **input monitoring**, so Logic's audio has your voice in it. The app uses Logic's audio for the video, so your voice isn't doubled. It still records the mic separately, but only to write captions and find clips. If you talked without going through Logic, turn on **Mic in video** for that take in the Library.

## Using it

1. Open Logic Pro and DAW Content Recorder. Logic is picked automatically. Click the **top half** of the preview to pick a different Logic window or drag out a region.
   - Everything Logic opens shows: plugin windows, the on-screen keyboard, the mixer. The picture follows Logic's window if you move it.
   - **Add app** (the violet button at the top right of the preview) adds another music app, like Splice, when it's over Logic. Its sound is recorded too. Only music apps are listed, and nothing is added until you pick it.
2. Click the **bottom half** to pick your camera and mic. With a 2-input interface (like a Scarlett 2i2), leave **Mic input** on **Auto**.
   - **Preview as** Instagram Reels, TikTok or YouTube Shorts (above the preview) draws that app's buttons and captions over your shot. Check it before you record so your face isn't hidden behind them.
   - **Drag** the top or bottom of the preview to move your Logic window or camera, and **pinch** to zoom in or out. **Reset** puts it back. Drag the **handle** on the line between them to change the split.
3. Press **Record Take** (⇧⌘R).
   - When you click into Logic, the app shrinks to a small floating widget with **Pause**, **Mark** ⭐ and **Stop**. Drag it anywhere. It never shows up in your video.
   - Hit **Mark** right after something good happens and you'll get a clip around that moment.
4. Stop, and clips and captions are made for you in the background.
5. Open the **Library** tab (⌘2):
   - **Edit Full Take** at the top opens the whole take in the editor, to cut it down yourself.
   - **Pre-made clips** below are clips the app cut for you, plus a ⭐ **Your mark** clip for each moment you marked. Click one to preview it, **Edit** to make it yours. **Remake** picks different moments.
6. In the **editor**, a timeline along the bottom shows the video, Logic's and your voice's levels, and captions. The tools are tabs at the top of the right-hand panel (drag its edge to resize it):
   - **Split** (⌘B) cuts at the playhead. Drag a piece to move it, drag its edges to trim. **Snap to beat** (S) keeps cuts on Logic's beat, and **Drums in** marks where the drums come in.
   - Pinch with two fingers on your trackpad to zoom the timeline. Space plays and pauses, Delete cuts, ⌘Z and ⇧⌘Z undo and redo.
   - **Words** shows what you said, one line per phrase with its time, following along as it plays. Click a word to jump there. Select words and press Delete to cut them; cut words stay crossed out, so click one to bring it back. Pauses of 2 seconds or more show on their own line, and you can cut those too.
   - **Captions** burns in what you say (fix misheard words there). **Text** adds a hook at the top.
   - **Export…** (⌘E) asks where to save a 1080×1920 MP4. It starts in `Movies/DAW Content Recorder/Exports`.

Takes are saved in `Movies/DAW Content Recorder` (change it under **Takes › Change…**). To rename a take, select it in the Library and press Return (or click the pencil by its title). Its folder and the exports named after it are renamed too. To delete takes, select them in the Library and press Delete. They go to the Trash.
