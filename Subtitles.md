# Subtitles

EVO shows the subtitles inside a video file (MKV, MP4 and others) and separate `.srt`
files. You can show two subtitles at once, for example English and a language you are
learning.

> **New in the next release after v0.13.0:** **Load from file**, the **Default font
> style** options, and the fix for **Auto subtitles**, which was saved but never used
> in v0.13.0 and earlier.

## Subtitles that load by themselves

Put the `.srt` next to the video, with the **same name**:

```
Movies/
  The Movie (2020).mkv
  The Movie (2020).srt
```

When **Settings → Subtitles → Auto subtitles** is on (the default), EVO loads that file
and shows it as soon as the video starts. With the setting off, the file is still
loaded, but subtitles start off. To show it, press **Down** during playback and
choose **EXTERNAL SRT**.

This works on USB drives (exFAT, FAT32 and [NTFS](NTFS-USB-Drives)), internal storage
and [network shares](SMB-Network-Shares).

## During playback

| Button | What it does |
|---|---|
| **Up** | Subtitles on or off |
| **Down** | Opens the subtitle menu |

In the subtitle menu:

| Button | What it does |
|---|---|
| **✕** | Use the selected track |
| **□** | Use the selected track as the **second** subtitle |
| **△** | Text size: small, medium, large |
| **Left / Right** | Subtitle timing: 0.1 s earlier or later |
| **L1 / R1** | Timing of the second subtitle |
| **○** | Back to the video |

## Load a subtitle from any folder

If your `.srt` has a different name, or sits in another folder or on another drive:

1. During playback press **Down** to open the subtitle menu.
2. Choose **LOAD FROM FILE...** at the bottom of the list.
3. EVO opens the video's own folder first. Only `.srt` files and folders are listed,
   with the subtitle files at the top.
4. Press **✕** on a folder to open it, or on an `.srt` to load it. EVO goes back to
   the video and shows the subtitle straight away.

Other buttons on that screen:

- **△** lists the places to look: this video's folder, each USB drive, **Internal
  Storage** (`/data`) and **Whole console** (every folder EVO can see).
- **○** goes up one folder. At the top it goes back.
- **L1 / R1** move a page at a time in long folders.

## Appearance settings

In **Settings → Subtitles**:

- **Default font style**: **Standard**, **Light** (thinner), **Rounded** or **Bold**.
- **Secondary subtitle position**: **Stacked above** the main one, or **Top of screen**.
- **Secondary subtitle colour**: yellow, cyan or white, so the two never look like one line.

Text size is set during playback with **△** in the subtitle menu.

## Known limits

- Separate subtitle files must be `.srt`. Subtitles inside the video file can be any
  format the file carries, including picture subtitles from Blu-ray rips (PGS).
- Text in Chinese, Japanese and Korean needs the Noto CJK fonts in
  `/data/evoplayer/fonts/`. Other scripts are built in.
