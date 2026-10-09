# Use Nuvio with EVO Player

Nuvio is a Stremio-style app: it shows catalogs of movies and shows from
*addons* and plays the streams those addons return. EVO Player opens Nuvio's TV
web app next to its navigation rail and hands the video to EVO's own player.

EVO does not search for or supply any content. What you can watch depends on
the addons you add, for example your own library or a service you subscribe to.

You can use the hosted Nuvio site, or run your own copy on a PC at home.

## What you need

- The PS5 with EVO Player installed.
- For the hosted site: nothing else.
- For your own copy: a PC on the same network, plus [Node.js](https://nodejs.org)
  and [Git](https://git-scm.com).

## Option A: the hosted site

1. On EVO's home screen open **Nuvio**.
2. Open its options and choose **Set server address**.
3. Type `https://web.nuvioapp.space` and confirm.
4. Open Nuvio. The site loads beside EVO's rail.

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

1. On EVO's home screen open **Nuvio**.
2. Open its options and choose **Set server address**.
3. Type the full address, including `http://`:
   ```
   http://192.168.0.20:4173
   ```
4. Open Nuvio.

## Add an addon

Nuvio's TV page has no box to type an addon address, so you add it from the
phone page:

1. Open Nuvio in EVO and go to its addon settings. It shows a link for adding
   addons from your phone.
2. On your phone, open the same site with `/?addonsRemote=1` on the end, for
   example `http://192.168.0.20:4173/?addonsRemote=1`.
3. Paste the addon's `manifest.json` address and save.

Your addons are kept by EVO and come back the next time you open Nuvio.

## Play something

1. Pick a title from a catalog.
2. Press **Play** and choose a stream.
3. EVO takes over: the video plays in EVO's own player with all its controls,
   audio tracks and subtitles. Press Back to return to Nuvio.

## Limits

- **A copy you build yourself has no Nuvio account.** Sign-in, QR login and
  cloud sync do not work, and there is no TMDB key, so some artwork and details
  may be missing. Addons and playback work.
- **Only streams the player can open are used.** A direct web address works.
  Torrent-only addons need a debrid service in between.
- **The page is modal.** EVO cannot draw over Nuvio while it is open; use the
  controller's Back button to return.
- **If you prefer native screens**, EVO's **Stremio Addons** provider talks to
  Stremio addons directly and does not need Nuvio at all.

## Troubleshooting

| Problem | What to check |
|---|---|
| Blank page or "Could not connect" | The address starts with `http://`, the port is right, and `npm run serve` is still running |
| Opens on the PC but not on the PS5 | You typed `localhost`. Use the PC's network address. Check the firewall |
| Press Play and nothing happens | Try the stream again. Some streams cannot be played, so pick another |
| Addons disappear | Add them again from the phone page and wait a few seconds before closing Nuvio |
| Hosted site will not load | Use your own copy (Option B) |

## Staying safe

Only add addons from sources you trust, and keep your copy on your home network.
Do not forward the port to the internet.

## Removing it

Stop the server with Ctrl+C. Delete the `NuvioTVSmart` folder to remove it.
