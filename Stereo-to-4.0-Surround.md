# Stereo to 4.0 surround (beta)

> **Beta.** This feature is new and has been tested on one setup so far (a PS5 Pro on
> firmware 13.60). If something does not work, see [Report a problem](#report-a-problem)
> at the bottom.

The screenshots were taken on a real console.

Most YouTube videos, many TV episodes and a lot of downloaded files have only **stereo**
sound. With a surround system that leaves your rear speakers silent. EVO can spread a
stereo track over four speakers (**4.0**), so the room fills with the ambience while the
voices stay in front.

This page also covers [phone calls on the controller speaker](#phone-calls-on-the-controller-speaker),
which lives on the same settings screen.

## Turn it on

**Settings → Audio → Upmix stereo to 4.0.**

![The Upmix stereo to 4.0 setting](images/audio-upmix-4-0.png)

- **Output channels** must be **Auto**. With Output channels on Stereo, the row is
  greyed out (Stereo means you want two speakers).
- The setting is read when a video starts. If you change it during a video, it applies
  from the next one.
- Your PS5 itself must be set up for your surround system (PS5 **Settings → Sound →
  Audio Output**). On a TV or headphones with only two speakers, the PS5 mixes it back to
  stereo, so there is nothing to gain.

## What you hear

| Speakers | What they play |
|---|---|
| Front left and right | The stereo track as it is |
| Rear (and side, on a 7.1 system) | The ambience: the parts of the sound that differ between left and right (crowds, rain, music reverb) |
| Centre and subwoofer | Nothing extra; voices stay in the front pair |

- Only **stereo** tracks are upmixed. A 5.1 or 7.1 track already uses your speakers and
  plays as it is.
- With **Audio passthrough** on, Dolby and DTS tracks still go to your receiver untouched.
  Stereo tracks in other formats (AAC, MP3, Opus and so on) are still upmixed.
- To check each speaker, use **Settings → Audio → Surround sound test**.

## Phone calls on the controller speaker

When someone in a film talks on the phone, EVO can play that voice through the
**DualSense speaker**, with a telephone sound, the way some games do.

**Settings → Audio → Controller phone audio.**

![The Controller phone audio setting](images/audio-controller-phone.png)

- **Audio passthrough must be off.** With passthrough on, the row is greyed out.
- EVO knows a call is happening from the **subtitles**, so subtitles must be on, and they
  must describe sounds (often called SDH or "for the hearing impaired"). A line counts as
  a phone call when it has a note such as `[on phone]`, `(over telephone)`, `[voicemail]`
  or `[speakerphone]`, or starts with `Caller:`, `Phone:`, `On phone:`, `Over phone:` or
  `Telephone:`.
- Text subtitles work (an `.srt` file or a text track in the video). Picture subtitles,
  such as those on Blu-ray rips, do not.
- During such a line the voice comes from the controller and the speakers dip a little,
  for about half a second after the line ends.

---

## Report a problem

Open an issue at
[github.com/sainsaji/EVO-PLAYER-PS5/issues](https://github.com/sainsaji/EVO-PLAYER-PS5/issues)
and say what speakers you have (for example 5.1 receiver, soundbar, TV), your PS5's audio
output setting, the file you played and what you heard. The
[Diagnostics and reporting problems](Diagnostics-and-Reporting-Problems) page shows how
to send EVO's log with it.
