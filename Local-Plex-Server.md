# Set up a local Plex server for EVO Player

This guide shows how to run Plex Media Server on a PC at home and watch it on
your PS5 with EVO Player. EVO plays your files directly (Direct Play), so the
PC does not have to convert them.

Plex works in EVO from version **0.14.0**. Older versions signed in but showed
an empty screen for many home setups.

## What you need

- A free Plex account ([plex.tv](https://www.plex.tv)).
- A PC (Windows, Mac or Linux) that stays on while you watch.
- The PC and the PS5 on the same home network.
- Your video files in a folder.
- EVO Player 0.14.0 or later on the PS5.

## 1. Install Plex Media Server

Download **Plex Media Server** for your system from
[plex.tv/media-server-downloads](https://www.plex.tv/media-server-downloads/)
and install it. On Windows it starts by itself and shows an icon in the
system tray. It listens on port **32400**.

## 2. Organise your files

Plex finds posters and episode lists by name, so use these layouts:

```
Movies/
  Movie Name (2020)/
    Movie Name (2020).mkv

TV Shows/
  Show Name (2019)/
    Season 01/
      Show Name - S01E01.mkv
      Show Name - S01E02.mkv
```

## 3. First-time setup

1. On the PC open `http://localhost:32400/web` in a browser.
2. Sign in with your Plex account. Use the **same account** you will use on
   the PS5. Plex links the server to that account; EVO finds the server
   through it.
3. Give the server a name.
4. Add a library: **Movies** for films, **TV Shows** for series. Point each
   one at your folder.
5. Let the first scan finish. Your titles appear with posters in the web page.
   If the library is empty here, it will be empty on the PS5 too.

## 4. Let the PS5 reach the server

1. If Windows asks whether Plex may use the network, click **Allow** (tick
   **Private networks**).
2. Find the PC's address: on Windows run `ipconfig` and read the IPv4 address,
   for example `192.168.0.20`.
3. Check that `http://192.168.0.20:32400/web` opens from your phone on the same
   Wi-Fi. If it does not, allow inbound TCP port **32400** in Windows Defender
   Firewall.
4. Give the PC a fixed address (a DHCP reservation in your router) so it does
   not change later.

You do **not** need Plex's **Remote Access** for this. EVO tries the server's
home-network address first.

## 5. Connect EVO Player

1. On EVO's home screen open **PROVIDERS** and choose **Plex**.
2. EVO shows **SIGN IN TO PLEX** with a code. On your phone or computer, open
   **[plex.tv/link](https://plex.tv/link)**, sign in to the same Plex account
   and type the code. EVO signs in by itself a few seconds later. The code is
   valid for a few minutes; press **Circle** to cancel.
3. Your server appears. Open it, then a library. Movies and shows appear with
   posters. For a series pick a season, then an episode.
4. Press **X** on a title, then **Play**.

When you stop a video, EVO tells Plex where you stopped, so your position and
watched status show in the Plex app on your other devices.

To sign out, highlight **Plex** in **PROVIDERS**, press **OPTIONS** and choose
**Sign out**.

## How EVO picks the connection

Plex gives each server several addresses: one on your home network, often a
secure `plex.direct` one, a remote one and a relay. EVO tries them in this
order and keeps the first that answers:

1. The home-network address (when the PS5 and the server are on the same
   network).
2. The same address over plain `http://` (this helps when your router blocks
   `plex.direct` names).
3. The remote address.
4. The Plex relay (slow, last resort).

A dead address costs about 3 seconds before EVO tries the next one, so the
first open can take a few seconds.

## Troubleshooting

| Problem | What to check |
|---|---|
| No server after sign-in | You signed in on the PS5 with a different Plex account than the server uses. Sign out (step 5) and use the server's account |
| The server is listed but has no libraries | No library is added yet, or the first scan is still running. Check in `http://localhost:32400/web` |
| Opening the server takes long, then fails | The PC is asleep or Plex is not running (tray icon). Or the firewall blocks port 32400: test from your phone (step 4.3) |
| Works at home, not elsewhere | Away from home EVO needs Plex **Remote Access** turned on (Server settings > Remote Access) |
| The code page says the code is wrong | The code expired. Press **Circle** and open Plex again for a new code |
| A file will not play | EVO plays files directly and does not ask Plex to convert them. Check that the same file plays in EVO from USB. If it does not, see [Diagnostics and Reporting Problems](Diagnostics-and-Reporting-Problems) |

## Staying safe

Your Plex account protects the server; EVO never sees your password, only the
sign-in token that plex.tv gives it. You do not need to forward any port on
your router for watching at home.

## Removing it

Uninstall Plex Media Server like any other program. In EVO, use **Sign out**
to forget the saved sign-in.
