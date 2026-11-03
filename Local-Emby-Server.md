# Set up a local Emby server for EVO Player

This guide shows how to run your own Emby media server on a PC at home and
watch it on your PS5 with EVO Player. Everything stays on your home network.

## What you need

- A PC (Windows, Mac or Linux) that stays on while you watch.
- The PC and the PS5 on the same home network.
- Your video files in a folder.
- EVO Player installed on the PS5.

## 1. Install Emby

Pick one.

**Option A: normal installer (easiest)**
Download Emby Server for your system from [emby.media/download.html](https://emby.media/download.html)
and install it. It starts automatically and listens on port **8096**.

**Option B: Docker**

Docker runs Emby from a ready-made package called an *image*. The official one
is **`emby/embyserver`** on [Docker Hub](https://hub.docker.com/r/emby/embyserver).
You do not build anything yourself.

1. Install Docker first: [Docker Desktop](https://www.docker.com/products/docker-desktop/)
   on Windows or Mac, or Docker Engine on Linux. Start it and wait until it says
   it is running.
2. Download the image (optional, step 3 does this for you if you skip it):
   ```
   docker pull emby/embyserver:latest
   ```
3. Start the server:
   ```
   docker run -d --name emby \
     -p 8096:8096 \
     -v /path/to/emby-config:/config \
     -v /path/to/your/movies:/mnt/share1/Movies:ro \
     -v /path/to/your/shows:/mnt/share1/Shows:ro \
     emby/embyserver:latest
   ```

Change the `/path/to/...` parts to real folders on your PC. On Windows write
them like `C:/Users/you/Videos/Movies`. The `:ro` means Emby can read your files
but never changes them. Check that it is running with `docker ps`; `emby`
should be in the list. To update later, run `docker pull emby/embyserver:latest`,
then `docker rm -f emby` and the `docker run` command again. Your settings are
kept in the config folder.

## 2. Organise your files

Emby finds posters and episode lists by name, so use these layouts:

```
Movies/
  Movie Name (2020)/
    Movie Name (2020).mkv

Shows/
  Show Name (2019)/
    Season 01/
      Show Name S01E01.mkv
      Show Name S01E02.mkv
```

## 3. First-time setup

1. On the PC open `http://localhost:8096` in a browser.
2. Follow the setup wizard and create your user.
3. When it asks for libraries, add one for **Movies** and one for **TV Shows**
   and point them at your folders. With Docker, use the folders inside the
   container (for example `/mnt/share1/Movies`).
4. Let the first scan finish. Posters appear as it goes.

Tip: choose a password you can type on a controller. EVO has no Quick Connect
for Emby, so you sign in with your user name and password.

## 4. Let the PS5 reach the server

1. Find the PC's address. On Windows run `ipconfig` and read the IPv4 address,
   for example `192.168.0.20`.
2. Check that `http://192.168.0.20:8096` opens from another device on your
   network, such as your phone.
3. If it does not open, allow Emby through the firewall. On Windows allow
   inbound TCP port **8096** in Windows Defender Firewall.
4. Give the PC a fixed address (a DHCP reservation in your router) so the
   address does not change later.

## 5. Connect EVO Player

1. On EVO's home screen open **PROVIDERS**, then highlight **Emby** and press
   **OPTIONS**.
2. Choose **Find server on network**. If EVO finds your server, pick it.
3. If it does not find it, choose **Set server address** and type the full
   address, including `http://`:
   ```
   http://192.168.0.20:8096
   ```
   Type just the address and port. EVO adds Emby's `/emby` path itself.
4. Press **OPTIONS** again and choose **Sign in**. EVO fills in the first user
   name the server lists, then asks for the password.
5. Open the library. Your movies and shows appear with posters. For a series
   pick a season, then an episode. If a title has several versions (for example
   4K and 1080p), EVO lets you choose which one to play.

EVO remembers where you stopped. When you open the title again it offers
**Resume**, and your watched status is kept on the server.

## Troubleshooting

| Problem | What to check |
|---|---|
| "Could not connect" | The address and port are right, it starts with `http://`, and the firewall allows port 8096 |
| Opens on the PC but not on the PS5 | You typed `localhost`. Use the PC's network address instead. Check both are on the same network |
| Server is not found automatically | Type the address by hand (step 5.3) |
| Wrong password | Highlight Emby, press **OPTIONS** and choose **Sign in as another user**. EVO replaces the saved login |
| Library is empty | The first scan is still running, or the folder path is wrong. Check **Manage Emby Server > Libraries** |
| A file will not play | Try another version of the same title, or check the file plays in the Emby web page |

## Staying safe

This setup is for your home network only. Do not forward port 8096 on your
router to the internet unless you secure it with HTTPS and a strong password.

## Removing it

Docker: `docker rm -f emby` (your config folder stays on disk).
Installer: uninstall Emby Server like any other program.
