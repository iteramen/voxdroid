# Store artwork and screenshots

The store listing lives in the fastlane layout under
[`fastlane/metadata/android/en-US/`](../../fastlane/metadata/android/en-US/), which Google Play,
IzzyOnDroid and F-Droid all read: `title.txt`, `short_description.txt`, `full_description.txt`,
`changelogs/<versionCode>.txt` (at most 500 bytes) and `images/`.

`images/icon.png`: 512 x 512 RGBA PNG, existing white microphone on black. Full square;
Play applies its own mask. `images/featureGraphic.png`: 1024 x 500 RGB PNG, same mark,
app name and descriptive copy. These are artwork, not fabricated app screenshots.

Regenerate with `python tools/render_play_artwork.py` (Pillow; Segoe UI on Windows
or DejaVu Sans on Linux). Different fonts can change the feature graphic;
the checked-in Windows render is the reviewed output. The mark geometry derives
from `app/src/main/res/drawable/ic_launcher_foreground.xml`.

**Screenshots** (`images/phoneScreenshots/`): captured with `adb exec-out screencap -p` on a
Pixel 10 (Android 17, 1080 x 2424) from a signed GitHub release. The display was set to
1080 x 2160 for the captures (`wm size`) and reset afterwards, because the native height is
beyond Play's 2:1 aspect-ratio limit. The top of each frame is cropped off because it showed the
phone's own notification icons; nothing else in them is edited.

- `1.png`: the main page's feature menu, 2026-11-28, cropped to the menu card, 1080 x 1760,
  at the native display size (the crop is within 2:1). Taken from the isolated `captiontest`
  debug build of `2dbebbb`, because no release had the menu's vector icons yet; the menu is the
  same layout and drawables a release builds. The status card above the menu is left out of the
  frame.
- `2.png`: 0.6.4 (`effb625`, versionCode 15), 2026-11-18, top 150 px cropped, 1080 x 2010. The
  Try page during a dictation, with the keyboard up and the recording pill showing its timer,
  Stop and cancel. The take was cancelled, so no audio was sent and there is no transcript.
- `3.png`: 0.6.7 (`c689457`, versionCode 18), 2026-11-28, top 150 px cropped, 1080 x 2010. The
  Triggers page.
- `4.png`: 0.6.7 (`c689457`, versionCode 18), 2026-11-28, top 270 px cropped (the status bar
  and the browser's tab strip), 1080 x 1890. The read-aloud picker over voxdroid's privacy policy
  in the browser, after a tap on the floating speaker: each readable text block outlined, and
  the hint pill. Nothing was read, so no text was sent.

No caption interaction or narration in progress is captured yet: each needs a speech server
answering with synthetic content.

Capture real screens from a release build using synthetic text. Do not expose tokens, private
endpoints, ordinary chats, other browser tabs or personal notifications. Do not invent
transcripts or alter controls to imply functionality. Record build SHA, version, device
dimensions and capture procedure here. If temporarily changing the device's display size,
save and restore its original override in a finally block. Save lossless RGB PNG files; no
alpha channel.

Run `python tools/check_play_package.py` for prepared artwork and text, or
`python tools/check_play_package.py --submission` to require screenshots too.
Passing this check is not Google approval or a completed release checklist.

References: [preview assets](https://support.google.com/googleplay/android-developer/answer/9866151)
and [icon specification](https://developer.android.com/distribute/google-play/resources/icon-design-specifications).
