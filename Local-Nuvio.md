# Use Nuvio with EVO Player

Nuvio is a Stremio-style app: it shows catalogs of movies and shows from
*addons* and plays the streams those addons return.

In EVO Player, **Nuvio opens in EVO's own screens** (like Jellyfin), using the
addons you installed in Nuvio. Nuvio's TV web app is still there as the **web
version**: highlight Nuvio and press **Triangle**. Use the web version to change
Nuvio's own settings. (Native screens need an EVO Player release newer than
v0.12.5; older ones only have the web version.)

EVO does not search for or supply any content. What you can watch depends on
the addons you add, for example your own library or a service you subscribe to.

You can use the hosted Nuvio site, or run your own copy on a PC at home.

## What you need

- The PS5 with EVO Player installed.
- For the hosted site: nothing else.
- For your own copy: a PC on the same network, plus [Node.js](https://nodejs.org)
  and [Git](https://git-scm.com).

## Option A: the hosted site

1. On EVO's home screen open **PROVIDERS**, then highlight **Nuvio** and press
   **OPTIONS**.
2. Choose **Set server address**.
3. Type `https://web.nuvioapp.space` and confirm.
4. Press **X** on Nuvio to open it in EVO's own screens.

If the hosted site does not load, it may be down. Use Option B instead.

## Option B: run your own copy

Nuvio's TV app is open source: [NuvioMedia/NuvioTVSmart](https://github.com/NuvioMedia/NuvioTVSmart).

### 1. Build it

On the PC:
```
git clone https://github.com/NuvioMedia/NuvioTVSmart.git
cd NuvioTVSmart
npm install
npm run build
```

### 2. Serve it

```
npm run serve
```
It listens on all network interfaces on port **4173**. To use another port set
`PORT` first: `PORT=8098 npm run serve` on Mac/Linux, or
`$env:PORT=8098; npm run serve` in Windows PowerShell. Leave this window open
while you watch.

### 3. Let the PS5 reach it

1. Find the PC's address. On Windows run `ipconfig` and read the IPv4 address,
   for example `192.168.0.20`.
2. Check that `http://192.168.0.20:4173` opens from another device on your
   network.
3. If it does not, allow inbound TCP port **4173** (or your port) in Windows
   Defender Firewall.

### 4. Connect EVO Player

1. On EVO's home screen open **PROVIDERS**, then highlight **Nuvio** and press
   **OPTIONS**.
2. Choose **Set server address**.
3. Type the full address, including `http://`:
   ```
   http://192.168.0.20:4173
   ```
4. Open Nuvio.

## Add an addon

1. In **PROVIDERS**, highlight **Nuvio** and press **OPTIONS**.
2. Choose **Add addon** and type the addon's address. It ends in
   `manifest.json`. Typing a long address with the controller is slow: the
   keyboard shows a phone address, so open it on your phone and paste the
   address there instead.
3. The addon is saved to your Nuvio profile, so the web version sees it too.

To take one off, choose **Remove addon** in the same menu, then the addon.

You can still add addons in Nuvio's web version (Triangle) or from its phone
page (the site's address with `/?addonsRemote=1` on the end). EVO's own Nuvio
screens pick them up the next time you open Nuvio. (Adding addons inside EVO
needs v0.13.0 or newer.)

You need a **stream addon** to play anything. Cinemeta and OpenSubtitles, which
Nuvio starts with, give no video. See
[Stremio addons in EVO Player](Stremio-Addons) for which addons do what, and
for setting up Torrentio with debrid.

## Play something

1. Open **Nuvio** and pick a title from a catalog (or a show → season →
   episode).
2. Press **X** and choose a stream.
3. The video plays in EVO's own player with all its controls, audio tracks and
   subtitles. Press Back to return.

## Limits

- **A copy you build yourself has no Nuvio account.** Sign-in, QR login and
  cloud sync do not work, and there is no TMDB key, so some artwork and details
  may be missing. Addons and playback work.
- **Only streams the player can open are used.** A direct web address works.
  Torrent-only addons need a debrid service in between.
- **The web version is modal.** EVO cannot draw over it while it is open; use
  the controller's Back button to return.
- **EVO's Stremio card** also talks to Stremio addons directly, with
  its own addon list, and does not need Nuvio at all.

## Troubleshooting

| Problem | What to check |
|---|---|
| Blank page or "Could not connect" | The address starts with `http://`, the port is right, and `npm run serve` is still running |
| Opens on the PC but not on the PS5 | You typed `localhost`. Use the PC's network address. Check the firewall |
| *"None of your addons gives streams"* | Add a stream addon in the web version. See [Stremio addons](Stremio-Addons) |
| *"Only torrent links were found"* | Set up debrid in the stream addon. See [Stremio addons](Stremio-Addons) |
| Press Play and nothing happens | Try the stream again. Some streams cannot be played, so pick another |
| Addons disappear | Add them again with **OPTIONS** → **Add addon** |
| Hosted site will not load | Use your own copy (Option B) |

## Staying safe

Only add addons from sources you trust, and keep your copy on your home network.
Do not forward the port to the internet.

## Removing it

Stop the server with Ctrl+C. Delete the `NuvioTVSmart` folder to remove it.
