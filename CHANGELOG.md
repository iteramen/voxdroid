# Changelog

Notable changes per release. Each release is a tag; a signed APK, its `SHA256SUMS` and a
build-provenance attestation are published from it on GitHub Releases.

## 0.7.2 — 2026-11-28

Changed
- The APK no longer carries the Android build plugin's encrypted list of dependencies, which
  F-Droid's scanner rejects. The Play bundle still includes it.

## 0.7.1 — 2026-11-28

Changed
- The status card's headline reads **Server reachable** once the speech server answers, instead of
  *Ready to dictate*, which the check could not promise: it sends no token, so it cannot tell
  whether the token or a transcription works. Until the first answer it reads *Checking the
  server…*.

Fixed
- The main page's menu icons are drawn icons, not characters from the phone's font. On a Pixel the
  Triggers row showed an empty box, and TalkBack read each icon aloud.

## 0.7.0 — 2026-11-28

Changed
- voxdroid is licensed under MIT, replacing PolyForm Noncommercial 1.0.0. Releases up to 0.6.7
  keep the license they shipped with.

## 0.6.7 — 2026-11-28

Fixed
- With tones on, a dictation starts listening as soon as you trigger it, as byovox does. The
  microphone used to wait for the start tone to finish, about half a second over Bluetooth. The
  tone now plays as recording starts and is part of the recording, as the privacy policy now says.

## 0.6.6 — 2026-11-22

Added
- **Line breaks** on the Cleanup page, off by default. With it on, a spoken "new line" or "new
  paragraph" becomes a line break in a multi-line field, such as a chat or a note. A single-line
  field, a clipboard copy and a caption get a space instead. The cleanup prompt does the
  conversion, as byovox's `polish.line_breaks` does, so it needs Cleanup on. Inserting a line
  break never presses Send.

## 0.6.5 — 2026-11-19

Fixed
- Read aloud's notices are visible again. They were toasts from the service, which Android drops
  for an app that may not post notifications, so a refusal such as a missing server address showed
  nothing. They now appear on a pill over the app in front.
- Read aloud's *pick the text* hint goes away when the picker closes. It used to stay for the rest
  of its four seconds, over the text being read.
- A microphone that refuses to start recording is released at once. It used to stay allocated
  until Android reclaimed it.

Removed
- The Stop action on read aloud's notification. voxdroid does not ask for the notification
  permission, so Android never showed that notification and the action could not be reached. The
  floating speaker stops a narration, as before.

## 0.6.4 — 2026-11-18

Fixed
- The pill no longer covers Android's navigation bar. With no keyboard up it sat at the bottom
  edge of the screen: on a three-button bar that is over Back, Home and Recents, and a long notice
  also covered Android's accessibility button, so taps meant for them landed on the pill. It now
  rests just above the bar.
- The status card warns when Android's accessibility button is assigned to voxdroid itself instead
  of to voxdroid button: a shortcut left over from 0.3.0, or one put on the wrong entry. Android
  then switches voxdroid off and on with each tap, or asks which of the two to use. The card names
  the shortcut to turn off and opens Accessibility settings.

## 0.6.3 — 2026-11-18

Added
- Android's accessibility button is back as a way to dictate. Since 0.4.0 voxdroid no longer asked
  Android for it, so a voxdroid shortcut set up under 0.3.0 did nothing. The Triggers page now
  offers one tap control out of three: the floating 🎤 control, Android's accessibility button, or
  nothing on screen. A tap does the same as before on either. The *Floating 🎤 control* switch
  becomes this choice: on reads as the floating control, off as nothing on screen.
- **voxdroid button**, a second entry in Android's Accessibility settings. Turning it on puts
  Android's accessibility button on screen and passes its taps to voxdroid; it reads nothing on
  screen and receives no keys. It is separate because Android keeps the button on screen for as long
  as a service that asks for it is on, so asking from voxdroid itself would add the button for
  everyone. A voxdroid shortcut left over from 0.3.0 does not dictate; turn it off.

## 0.6.2 — 2026-11-16

Fixed
- A notification sound no longer stops read aloud. Android asks the playing app to lower its
  volume for one, and read aloud took that as losing the audio. A call or another app's playback
  still stops it.

## 0.6.1 — 2026-11-16

Fixed
- Read aloud no longer waits for a part of a long text to finish playing before it requests the
  speech for the next one, which left a silence at every boundary; a pause remains only when the
  server answers slower than the part plays. A part now ends at a sentence end when there is one
  in its second half, rather than at the last space before 500 characters.

## 0.6.0 — 2026-11-15

Added
- Optional dictation log under Delivery, off by default: one text record per take that ends with
  text, silence or a failure, with its retries and connection failures, kept on the phone for 30
  days and excluded from backup and device transfer. No audio or tokens. Turning it off or Delete
  the dictation log erases every record and the take in flight.
- *Show the dictation log* under Delivery: takes newest first, and per entry the raw and delivered
  text, outcome, details, retries and connection events. Copy puts the entry on the clipboard as a
  report, marked sensitive so Android shows no preview. Turning the log off or deleting it empties
  an open viewer. The log screens show no thumbnail in Recents.
- **Report** on a dictation log entry: an editable preview of the report, then *Continue to
  GitHub* opens the browser at a pre-filled voxdroid issue for you to submit. The text travels in
  the link, under 8 KiB, with long texts cut and marked. Nothing is sent before Continue, and the
  app never posts or signs in. Copy and Report share one text, with an empty Expected block; a
  report too long for the link starts from that text shortened.
- A *Cleanup miss* issue template.

Fixed
- A speech or cleanup server's reply made of deeply nested JSON no longer crashes the app; it
  is reported as a malformed reply. A reply body is read up to 1 MiB, down from 10, and text
  longer than 100,000 characters is cut before it is typed or copied.
- After Stop was tapped on a read-aloud notification, switching voxdroid off in Accessibility
  settings left the service running, a recording in progress included. It now stops with the
  switch.
- A microphone that fails to start shows a fixed message on the pill, not the system's error
  text; a phone that cannot record at 16 kHz is still named as such.

Changed
- The privacy policy describes the dictation log; the speech client logs a fixed category when a
  request got no response and was resent once.
- *Enable voice-message captions* is stored off Android backups and device transfers, like the
  read-aloud switch, so neither comes back on with a restore. After this update captions are off
  until you turn them on again.
- A read-aloud language that has its own token but no base URL of its own no longer sends that
  token to the English server: reading in that language is refused with a message until it has
  its own URL or *Use the English/default TTS token* is on.
- The dictation log stores a detected language only when it is a language code and a score; the
  token box opts out of Android autofill.
- The privacy policy, the security policy and the Play accessibility declaration now describe the
  floating control's check of the screen in front (the app, its focused field, the lock screen)
  on every screen change, and that read aloud re-reads the block you chose while it speaks. With
  *Floating 🎤 control* and read aloud both off, that check no longer runs. The plain-http
  switch and its confirmation name read aloud among what they cover.

## 0.5.0 — 2026-11-14

Added
- Optional Easy start with Groq under Speech, with a setup guide and explicit destination
  confirmation. Fills speech/cleanup settings; users enter their own key. Existing installations
  are not switched automatically, and old default tokens cannot follow the new endpoints.

Fixed
- A Telegram voice note whose Share tap never opens sharing now shows download/retry guidance
  after four seconds, rather than silently waiting. Missing Share and unreadable audio also have
  actionable notices. Waiting in an open chooser is unaffected; no audio is auto-downloaded.
- Caption notices use a floating overlay, so Android cannot silently suppress them when
  notifications are disabled. Full guidance wraps independently of the dictation pill.
- Standard STT providers that explicitly reject `language_candidates` get a bounded retry
  with standard fields, without requiring the configured language list to be deleted.
- Long dictations with a short pause use byovox's duration-weighted no-speech score
  instead of discarding the whole take because one segment looks silent.
- Settings follow setup order; Backup and restore uses the standard back arrow,
  and the external Privacy policy link no longer has a submenu chevron.

## 0.4.3 — 2026-11-13

Changed
- Add smaller explanatory subtitles to Backup and restore, Read aloud and Privacy policy,
  using the same two-line menu layout as the other Settings rows. The privacy subtitle
  explicitly says that it opens a web page.

## 0.4.2 — 2026-11-13

Fixed
- Floating controls keep their nearest corner and edge margins across rotation, service restart
  and one/two-button layouts, staying clear of system bars and display cutouts. Existing saved
  positions migrate on first display; encrypted settings backups retain the new placement.
- Backup and restore and Read aloud now have icons and navigation arrows matching the other
  Settings rows.

## 0.4.1 — 2026-11-12

Changed
- Restore a compact translucent floating pill with clear vector microphone and speaker icons.
  Drag either icon to move it; no separate handle is needed. A drag does not activate the button.
- Use a circular control when only one action is available. Keep 48 dp touch targets and
  accessible button labels, and update the Settings/README instructions.

## 0.4.0 — 2026-11-12

Added
- Optional read aloud: tap the floating speaker, choose a visible read-only text block, and hear
  it through your own TTS server. Tap again to stop. English is the first release target;
  Hebrew/Russian configuration is scaffolded and refuses if its voice is not configured.
- Separate TTS endpoint, model, voice and token settings, with explicit enablement consent.
  TTS configuration and tokens join encrypted settings export; consent stays local and excluded
  from backups. Narration does not require microphone permission.

Fixed
- Telegram captions recognize selected voice waveforms exposed as SeekBar nodes in Telegram
  13.2.1, retaining the single-note, voice-marker and conversation safety checks.
- Cleanup responses explicitly marked incomplete fall back to the original transcript instead
  of inserting truncated text.
- Cancelled dictation and narration network requests release the worker promptly for the next
  request. Already transmitted requests cannot be recalled from a server.
- Unrelated page updates no longer interrupt an unchanged chosen narration block. Changes to
  that block, leaving its source, Stop and screen-off still cancel playback.
- Narration prevents automatic screen timeout during synthesis and playback, releasing the
  flag when it finishes or fails. Manual screen-off still cancels.
- The app's Try screen exposes its microphone control, while settings and password fields
  remain excluded and narration is unavailable in the app's own windows.

Security
- STT and cleanup failure diagnostics omit response bodies and raw exception messages at every
  log level. Fixed failure categories and HTTP status remain available. Privacy policy updated
  2026-11-12 to describe this behavior and explicit read aloud.
- TTS endpoints reject user information, query/fragment components and malformed host forms
  before connection. Transport cancellation stays off the accessibility thread.
- Security, privacy, Android accessibility wording and Play declaration drafts cover the
  selected-text-to-TTS flow and media-playback foreground service. No Play approval is claimed.

## 0.3.0 — 2026-11-07

Added
- Password-protected settings export/restore, including API tokens and language lanes, for a
  reinstall or new phone. Audio, transcript history, caption consent and Android permissions are
  excluded. The backup is verified before reporting success; restore verifies the applied settings.
- Private voice-message captions for selected Telegram and WhatsApp Ogg/Opus notes: native Share,
  a floating reading panel, explicit Copy/Close, and Re-transcribe through a fresh share. Separate
  switches enable captions and remember transcripts for 30 days; both are off by default.
- An isolated `-PcaptionTest=true` debug package and a local fixture server for handset validation.

Changed
- Caption regression coverage now includes real chat switches, cache deletion/off-on during
  processing, long/RTL panel scrolling, normal dictation and invalid share refusals.
- Telegram recognizes the native "1 Selected" toolbar format and keeps selected-mode labels out
  of conversation identity, preserving the original chat context through native Share.
- WhatsApp selection uses reported view IDs and the selected-message toolbar's own Share control;
  routine header checks avoid walking the message list. Re-transcribe has its own full-width row
  for readability at large font sizes.
- Privacy, security and accessibility documentation describes the caption integration, its
  temporary audio file, foreground selection metadata and hearing-accessibility purpose. Handset
  acceptance and remaining platform/fixture qualification are tracked in `docs/testing.md`.

## 0.2.1 — 2026-11-05

Added
- Groundwork for private voice-message captions, for people who are deaf or hard of hearing. The
  processing code is in the app and unused: no voice message is received or transcribed yet.

Changed
- A dictation cancelled while its upload got no response no longer sends that upload's one retry.
- The privacy policy (effective 2026-11-05) says so, and describes the planned voice-message
  caption flow.

## 0.2.0 — 2026-11-05

Added
- Tones on start, done and error, matching byovox: on by default at 5 % volume, with their own
  switch and volume on the Triggers page, quiet on silent, vibrate and Do Not Disturb. The start
  tone finishes before the microphone opens.

Changed
- A failure or refusal notice stays up for 4 seconds; `silence` and `copied to the clipboard` stay
  2.5 seconds.
- A connection failure to the STT endpoint, a lane or the cleanup endpoint reads `timed out` or
  `unreachable` instead of `transport`. For a host in 100.64.0.0/10 or under `.ts.net`, the pill
  also asks `Tailscale not connected?`.

Fixed
- The screen no longer times out mid-take and throws the dictation away: it stays on while
  recording and while the transcript and cleanup are pending. Locking the screen still cancels.

## 0.1.1 — 2026-10-13

Fixed
- ChatGPT, Grok and other Jetpack Compose apps no longer refuse with `no text field` while their
  text box is focused and the keyboard is up.

## 0.1.0 — 2026-10-10

Added
- A signed APK on GitHub Releases, and [docs/sideload.md](docs/sideload.md) on installing it.
- Dictation through an accessibility service, with Gboard staying up: hold volume-down or tap the
  accessibility button, and the text lands at the cursor of the focused field.
- Speech-to-text against your own OpenAI-compatible server, with an optional cleanup pass that
  falls back to the raw transcript, a glossary, and a no-speech gate that drops a silent take. A
  take is capped at five minutes.
- Per-language routing: a take follows Gboard's language, with an optional server lane per
  language and auto-detection over the languages you list.
- The pill: elapsed time, Stop, ✕ while recording, Retry, and the failing stage on an error.
- The settings app: a status card that names what is missing and fixes the first problem, and
  pages for Speech, Triggers, Delivery, Cleanup and Languages.
- When the service is off, the status card's button opens Android's Accessibility settings.
- A fresh install's language list is the phone's language plus English.
- Haptic cues at start, done and error; no take during a phone call unless allowed.
- An "Allow insecure (http) endpoints" switch, off by default: plain http is refused except to
  this phone.
- A privacy policy, linked from the main screen once it is published, and a security policy.
- The main screen's title row shows the version and build, for example `0.1.0 (1a2b3c4)`.
- A design document: docs/design.md.

Changed
- A take over 60 seconds asks the server for voice-activity detection, and is resent without it
  if the server refuses.

Fixed
- A field that reports itself as a password field never receives text.
- Control and invisible Unicode characters in a reply are removed before typing; Hebrew and emoji
  joiners are kept.
- With "Capitalise the first word" off, a leading "I" keeps its capital.
- A bearer token is redacted from error and log lines, replies are capped at 10 MiB, and
  redirects are not followed.
- A cancelled take starts no request it had not started yet.
- The pill's notices wrap instead of being cut, and the pill stays centred.
- The ready card stays readable on every wallpaper, and long switch titles wrap.
