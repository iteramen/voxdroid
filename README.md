# voxdroid

voxdroid is an Android dictation app, made first for people whose hands hurt or do not obey (RSI,
motor impairment) and for anyone who would rather talk than type. It runs as an accessibility
service, so your own keyboard stays up: hold volume-down or tap the floating 🎤 control, speak,
stop, and the text lands at the cursor. Your speech goes to a speech-to-text server you choose, never
to one voxdroid runs. Its desktop sibling is [byovox](https://github.com/iteramen/byovox).

## What you need

- Android 13 or later.
- An OpenAI-compatible speech-to-text server the phone can reach, one that answers
  `POST <base URL>/audio/transcriptions`. whisper.cpp's `whisper-server` is one, started with
  `--inference-path /v1/audio/transcriptions` ([byovox's README](https://github.com/iteramen/byovox#readme)
  walks through it); its base URL is then `https://<host>:<port>/v1`.
- Optional: an OpenAI-compatible chat model (`POST <base URL>/chat/completions`) for the cleanup
  pass, which adds punctuation and removes fillers.
- `https://`, or plain `http://` only over a network that encrypts by itself, such as Tailscale or
  WireGuard (see [Privacy in brief](#privacy-in-brief)).

What voxdroid sends to the speech server: the recording as `file` (16 kHz mono WAV), `model`,
`response_format` (`verbose_json` while the no-speech gate is on, else `json`), `language` or
`language_candidates`, the glossary as `prompt` if you set one, and `vad=true` on a take longer than
60 seconds (sent once more without it if the server answers that with an HTTP error).
`language_candidates` is an optional whisper.cpp server extension, not in upstream whisper.cpp;
some servers ignore it; a recognized HTTP 400 rejection triggers a bounded standard-fields retry.
The reply needs `text`; `segments[].no_speech_prob` feeds the
no-speech gate and `language_probabilities` the auto-detect routing below.

## Install

- **Google Play:** coming soon.
- **GitHub:** a signed APK on [Releases](https://github.com/iteramen/voxdroid/releases).
  [docs/sideload.md](docs/sideload.md) walks through Android's hurdles for an app from outside
  Play: allowing the install, Play Protect, and the restricted setting that blocks a sideloaded
  accessibility service.
- **From source:** build as [CONTRIBUTING.md](CONTRIBUTING.md) describes, then
  `adb install -r app/build/outputs/apk/debug/app-debug.apk`.

## Set up

For hosted speech, choose **Speech → Easy start with Groq** and follow the
[Easy start guide](docs/easy-start.md). After confirmation it fills the speech/cleanup settings;
you create a Groq key and paste it into both token fields. Existing installations never switch
automatically. You can also configure your own servers as below.

Open voxdroid. The status card at the top lists what is still missing, and its button fixes the
first item:

1. **Turn on the service.** The button opens Android's Accessibility settings; turn voxdroid on
   there. The floating 🎤 control appears outside Voxdroid settings. On the Triggers page you can
   tap Android's accessibility button instead, or have nothing on screen; the accessibility button
   also needs **voxdroid button** turned on in Android's Accessibility settings.
2. **Grant the microphone.**
3. **Speech:** the STT endpoint (the base URL; voxdroid appends `/audio/transcriptions` itself),
   a bearer token if your server needs one, the model name (sent as `model`; whisper.cpp ignores
   it), and an optional glossary of terms to spell your way.
4. **Languages:** *Your languages* starts as the phone's language plus English. Each language has
   its own page:
   - **Use Gboard's language:** on, a take is sent as that language while your keyboard is on it;
     off, voxdroid auto-detects among your languages. On by default for Hebrew only.
   - **Lane URL:** an optional server of its own for that language, such as a fine-tuned model.
     With the no-speech gate on, an auto-detected take heard as that language at 0.5 or more is
     sent on to its lane.
   - **Send the STT token** and **Token for the lane:** a lane on another server than the STT
     endpoint gets no token unless you give it its own or turn the switch on.
5. **Cleanup** (optional): an endpoint and a model. The pass does nothing until both are set, and
   on any failure the raw transcript is typed instead.

When everything is in place the card turns green, reads **Server reachable** once the speech
server answers, and offers **Try a dictation**. While the screen is open, it checks every five
seconds that the server answers. The check sends no token, so it does not prove the token or a
transcription works: **Try a dictation** does.

## Dictate

- **Start:** hold volume-down (500 ms by default, at least 300; Triggers page) or tap the
  floating 🎤 control (or Android's accessibility button, if you chose it). Recording starts at once, with the start tone
  when tones are on, and the pill appears above the keyboard with a red dot and a timer. A quick volume-down press while idle still lowers the volume.
- **Stop:** press volume-down, tap the floating 🎤 control or the accessibility button again, or tap **■ Stop** on the pill.
  There is no silence timeout: pause to think as long as you like. A take stops itself at five
  minutes and is transcribed.
- **Discard:** tap **✕** while recording. Turning the screen off abandons the take at any stage.
- **The text** lands at the cursor of the field that was focused when you started, with a space in
  front when needed. Line breaks become spaces, and one trailing period comes off (Cleanup page).
  With **Line breaks** on (Cleanup page, off by default), a spoken "new line" or "new paragraph"
  becomes a line break in a multi-line field; a single-line field and the clipboard still get
  spaces.
- **Errors** name the failing stage on the pill (`stt timed out`, `stt[he] HTTP 502`); after a failed
  transcription, **↻ Retry** sends the same audio again without re-speaking.
- **Refused:** a password field; a phone call in progress, unless *Dictate during a call* is on; no
  text field, or a field that changed before the text arrived, unless the Delivery page is set to
  *Copy to the clipboard*.
- **Dictation log** (Delivery page, off by default): *Keep a dictation log* records each take's
  raw and delivered text, outcome, retries and connection failures on the phone for 30 days, never
  audio or tokens, out of backups. Turning it off or *Delete the dictation log* erases it. *Show
  the dictation log* lists takes newest first; an entry shows both texts, its outcome, details and
  retries, and **Copy** puts them on the clipboard as a report, marked sensitive. **Report** opens
  an editable preview of that report; only *Continue to GitHub* there sends it, as a pre-filled
  [cleanup-miss issue](.github/ISSUE_TEMPLATE/cleanup-miss.md) in your browser that you submit
  yourself.
- Drag the pill up or down; it keeps that height above the keyboard. With *Vibrate on start and
  done* on, a click marks a start and a landing, and a double click a failure or a refusal.
  *Tones on start and done* (on by default) beeps for the same moments, at *Tone volume (%)* (5 by
  default), and stays quiet while the phone is on silent or vibrate or Do Not Disturb is on.

## Privacy in brief

voxdroid has no server, account, analytics, advertising or crash reporting. Your dictation's audio
goes only to the servers you configure, is held in memory and is never written to disk; its text is
kept only if you turn on the dictation log. Your bearer tokens stay
in app-private storage, out of Android's backups. Plain `http://` to anything but the phone itself
is refused until you turn on *Allow insecure (http) endpoints*. The full statement is the
[privacy policy](docs/privacy.md); the threat model and how to report a vulnerability are in
[SECURITY.md](SECURITY.md).

How it works: [docs/design.md](docs/design.md).

## Private voice-message captions

Version 0.3.0 adds readable Telegram and WhatsApp voice notes for people who are
deaf or hard of hearing. Enable **Voice messages → Enable voice-message captions**, open a
conversation, long-press one downloaded voice note, and tap the Voxdroid floating 🎤 control.
Choose **Caption with Voxdroid** in Android's share chooser. A private, scrollable caption appears
over the same conversation, with **Copy**, **Close**, and **Re-transcribe**. Nothing is sent or
pasted into the chat. Microphone permission is not needed for captions.

It uses your speech, language and cleanup settings. Ogg/Opus notes up to five minutes and 32 MiB
are supported initially; native Share controls currently require the supported English app UI.
**Remember voice-message transcripts** is a separate switch, off by default. It keeps text and an
audio fingerprint for 30 days, never audio; **Delete all** erases the remembered text. Re-transcribe
asks you to select and share the original note again because its temporary URI is not retained.
See the [privacy policy](docs/privacy.md#voice-message-captions) and the
[handset validation checklist](docs/testing.md#private-caption-integration). The feature has produced private real-server captions
in both WhatsApp and Telegram, including owner-confirmed results. Cache/refresh and several
cancellation checks also passed; the checklist names the remaining handset cases.

## Keep your configuration

Open **Backup and restore → Export encrypted settings** before reinstalling or changing phones.
The password-protected file includes API tokens, endpoints, languages, cleanup, triggers and cues.
Keep the file and its passphrase safe; there is no passphrase recovery. Use **Restore encrypted
settings** on the new installation. Audio, caption history and the dictation log are excluded; accessibility,
microphone access and caption consent need enabling separately. Normal updates signed with the
same key preserve configuration automatically. See [installation and migration](docs/sideload.md#configuration-and-signing-key-changes).

## License

[MIT](LICENSE). Bug reports and ideas are welcome as
[issues](https://github.com/iteramen/voxdroid/issues); code contributions are not accepted
([CONTRIBUTING.md](CONTRIBUTING.md)).

## Read aloud

Open **Read aloud**, configure your TTS base URL (for example `http://<tailnet-host>:8770/v1`),
model and voice, then enable it after reviewing the disclosure. With Kokoro, English can use
`kokoro` and `af_bella`. Enable remote HTTP explicitly only when appropriate for your connection.
Tap 🔊 on the floating control, then tap an outlined read-only text block. Tap 🔊 again to stop;
leaving the source view or locking the phone also cancels. Drag either icon to move the control. 🎤 retains
dictation and selected voice-note captions; volume-down still dictates. Read aloud needs no mic
permission. Text and generated speech stay in memory on the phone; your server has its own policy.

English is the first target. Hebrew and Russian settings are scaffolded, require supported voices,
and refuse unconfigured language requests. Chunk routing uses dominant script, not language
understanding; Latin-script text uses the English/default endpoint.
