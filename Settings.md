# Settings

The screenshots were taken on a real console (EVO 0.13.7).

Settings has six sections, listed down the left. Pick one with **Up/Down** and press **Right** or **Cross** to go into its rows. While you are in the rows, the section list shrinks to its icons so every setting is shown in full; press **Left** to bring it back.

The card on the right is a **preview**: a picture of what the highlighted setting does, its choices, and a short explanation. Change a value with **Cross** (or Left/Right on a value).

## Video & Display

![Video & Display settings](images/settings-video.png)

| Setting | What it does |
|---|---|
| Default Aspect Ratio | Sets how video fills the screen: fit keeps its shape, fill crops the edges, stretch fills the screen and distorts. |
| Resume Playback | Picks a film up where you stopped instead of from the start. |
| Skip Intros & Credits | Off never offers a skip. Ask shows a Skip button during an intro or credits and Triangle presses it. Auto skips by itself once and says so. |
| Video Decoder | Hardware decoding is smoother and cooler. Software is for odd formats. |
| Upscaling | Soft video below your screen's resolution looks crisper. Higher modes cost more GPU. |
| AI Network | A bigger network gives a sharper picture but is heavier. Maximum is for PS5 Pro. |
| 120 Hz Output | 24 fps film plays more evenly on a 120 Hz output. The TV goes black briefly on each switch. |
| HDR Output | Highlights like the sun and lamps get brighter without clipping. Needs an HDR10 TV. |
| HDR Peak | Fits bright HDR films to your TV's real peak, shot by shot for Dolby Vision, instead of leaving it to the TV. Set your TV's peak (about 1500 nits for an LG G5) and turn its dynamic tone mapping off. |
| Network Buffer | How far ahead network streams load. A bigger buffer rides out Wi-Fi drops but uses more memory, and very high bitrate files get less than you pick. Applies from the next file. |

## Audio

![Audio settings](images/settings-audio.png)

| Setting | What it does |
|---|---|
| Volume Boost | Makes quiet files louder. Very loud passages are cut off cleanly instead of wrapping into noise. Has no effect on Dolby/DTS passthrough. |
| Audio Delay | Shifts sound against picture to fix lip-sync on a TV, soundbar or Bluetooth speaker. Positive = sound later. |
| Output Channels | Stereo mixes 5.1 and 7.1 down to two speakers or headphones. |
| [Upmix Stereo to 4.0](Stereo-to-4.0-Surround) | Extracts ambient sound and expands stereo tracks across your surround speakers (quadraphonic 4.0). Requires Output Channels set to Auto. |
| Audio Passthrough | Sends Dolby and DTS untouched to your receiver over HDMI. |
| [Controller Phone Audio](Stereo-to-4.0-Surround) | Plays in-movie phone conversations and telephone voices through your DualSense controller speaker, just like in games. |
| Audio Language | The audio track a film starts with when it has several languages. Auto takes the first one. |
| Surround Sound Test | Plays a tone through each speaker so you can check your layout. |
| Navigation Sounds | A soft click when you move and press buttons. |

## Subtitles

![Subtitles settings](images/settings-subtitles.png)

| Setting | What it does |
|---|---|
| Auto Subtitles | Loads subtitles on its own when a file has them. |
| Subtitle Language | The subtitles chosen when a film opens: embedded tracks first, then online subtitles from your Stremio addons. Forced (signs only) tracks are only picked when the audio is already in your language. |
| Default Font Style | Picks the typeface for on-screen subtitles. |
| [Subtitle Size](Subtitles) | How big subtitles are. The size button in the player's subtitle menu changes it for one session. |
| [Subtitle Colour](Subtitles) | The colour of the main subtitle line. Picture subtitles (Blu-ray, DVD) keep their own colours. |
| [Subtitle Position](Subtitles) | Raises subtitles from the bottom, for TVs that cut the edge or films with text low in the frame. |
| [Subtitle Background](Subtitles) | What sits behind the text so it stays readable on bright scenes. Subtitles burned into a server transcode are part of the picture and cannot change. |
| Secondary Subtitle Position | Where the second line of dialogue goes when two tracks are shown. |
| Secondary Subtitle Colour | A different colour keeps the two lines apart. |

## Interface & Storage

![Interface & Storage settings](images/settings-interface.png)

| Setting | What it does |
|---|---|
| Theme | Changes the colours of the whole app. |
| Controller Lightbar | The DualSense light follows the theme accent. |
| Folders First | Lists folders above files in the USB browser. |
| Keyboard Input | The virtual keyboard is drawn by EVO. The native one is the PS5 system keyboard. |
| [Phone & Log Port](Phone-and-Log-Port) | EVO checks the port is free before it saves it. If it is busy at start-up, EVO tries the next nine and shows the one it got. |
| [Phone Casting (DIAL)](Cast-YouTube-from-Your-Phone) | Allows casting YouTube from your phone directly to EVO Player (DIAL receiver on port 8765). |
| [Cast to EVO Player](Cast-YouTube-from-Your-Phone) | Plays YouTube casts in EVO Player, full length up to 1080p60, instead of the 720p WebKit browser. |
| [Play a Youtube Link](Play-a-YouTube-Link) | Paste or type a YouTube link (or use the phone page) and EVO plays the whole video, up to 1080p60. |
| Ask Which Live Stream | Lets you choose the format and quality each time you open a live channel. |
| Play Best Addon Stream | Plays the best source at once: Remux and high bitrate, Dolby Vision or HDR, already cached on your debrid service. The full list is in OPTIONS on the title. |

## System & Diagnostics

![System & Diagnostics settings](images/settings-system.png)

| Setting | What it does |
|---|---|
| [Report a Problem](Diagnostics-and-Reporting-Problems) | The report has EVO's log, version and settings. Passwords and tokens are taken out. |
| [Report the Last Run](Diagnostics-and-Reporting-Problems) | The log of the run before this one. Use it when EVO crashed or froze and you reopened it. |
| [Debug Overlay](Diagnostics-and-Reporting-Problems) | Shows live performance numbers on screen. |
| Developer Tools | System diagnostics and performance stats. |
| Console | The console EVO detected. Some features, like Maximum AI upscaling, need a PS5 Pro. |
| Memory | How much GPU memory EVO was given. A PS5 Pro gives about 1.2 GiB more to the Pro memory package. Standard mode is the normal amount. |
| Software Update | Checks GitHub for a newer EVO. It downloads only after you say so, checks the file against GitHub's checksum, and replaces the installed image just once, when you confirm. EVO then closes; open it again from the Games row. |
| Quit EVO | Releases everything, then close EVO from the switcher. |

## Experimental

![Experimental settings](images/settings-experimental.png)

| Setting | What it does |
|---|---|
| Motion Smoothing | Pans and sports look fluid. Films can look too smooth, and fast motion can show haloes. |
| Match Video Frame Rate | Outputs the video's own rate (24p or 50 Hz) so motion has no judder. |
| Deep Blacks | Dark scenes look deeper instead of washed out. Best on OLED and HDR screens. |
| Web Browser | Enables the built-in Prospero Web browser section on the navigation rail. Unfinished experimental feature. |

---

## Report a problem

Open an issue at [github.com/sainsaji/EVO-PLAYER-PS5/issues](https://github.com/sainsaji/EVO-PLAYER-PS5/issues) and say which setting and value you used. [Diagnostics and reporting problems](Diagnostics-and-Reporting-Problems) shows how to send EVO's log with it.
