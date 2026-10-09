# Local Jellyfin test server

How we run a Jellyfin server on the development PC so EVO Player's native
Jellyfin screens can be tested on a real console. It is a throwaway test
server: a few sample files, a test user and no internet exposure.

## What you need

- A PC on the same network as the PS5, with Docker installed.
- Some video files, and optionally a small TV show folder.
- EVO Player running on the PS5.

## 1. Prepare the media

Jellyfin needs the files in folders it can mount. We use two:

| Folder on the PC | Mounted in the container | Library type |
|---|---|---|
| a folder of test movies | `/media/Movies` (read-only) | Movies |
| `emby_media/TV` in the repo | `/media/TV` (read-only) | Shows |

For TV, use Jellyfin's naming so series, seasons and episodes are found:

```
TV/
  EVO Test Show (2024)/
    Season 01/
      EVO Test Show S01E01.mp4
      EVO Test Show S01E02.mp4
```

## 2. Start the server

Run this on the PC (the host, not inside the dev container). Change the three
host paths to your own:

```
docker run -d --name jellyfin-test \
  -p 8097:8096 \
  -v /path/to/jellyfin_config:/config \
  -v /path/to/jellyfin_cache:/cache \
  -v "/path/to/test movies":/media/Movies:ro \
  -v /path/to/TV:/media/TV:ro \
  jellyfin/jellyfin:latest
```

Notes:

- Jellyfin listens on 8096 inside the container. We publish it as **8097** on
  the PC so it does not clash with an Emby test server on 8096.
- Keep the config and cache folders outside the container so the setup survives
  a restart.
- Run it on the PC itself. The console must be able to reach the port.

## 3. First-time setup (in a browser on the PC)

1. Open `http://localhost:8097` and follow the setup wizard.
2. Create a test user. We use a throwaway name and password (`evo` / `evo`).
   Do not reuse a real password: it is typed on the console and saved on it.
3. Add two libraries: **Movies** pointing at `/media/Movies` and **Shows**
   pointing at `/media/TV`.
4. Let the first library scan finish.

## 4. Let the console reach it

- Find the PC's LAN address with `ipconfig` (for example `192.168.0.13`).
- Allow inbound TCP **8097** in Windows Firewall, or the PS5 will time out.
- Check from the PC that `http://<PC-LAN-IP>:8097` opens.

## 5. Connect EVO Player

1. On the home screen open the **Jellyfin** provider.
2. Open its options and choose **Set server address** (or **Change server**).
3. Enter the full address with the scheme: `http://<PC-LAN-IP>:8097`.
4. Choose **Sign in** and enter the test user. **Quick Connect** also works:
   enable it in the Jellyfin web settings, then enter the 6-digit code.
5. Open the library: posters, series, seasons and episodes should appear.
   If a title has several versions, EVO shows a version picker.

## Checking that it works

- Play a movie and an episode all the way, then stop partway through one.
  Back in EVO the title should say **Resume from ...**.
- Watched state and the resume position sync back to the server. Confirm in the
  Jellyfin web UI that the episode is marked as played.

## Troubleshooting

| Symptom | Likely cause |
|---|---|
| Could not connect | Wrong address or port, or Windows Firewall blocking 8097 |
| Works in a PC browser, not on the PS5 | The PC and PS5 are on different networks, or you used `localhost` |
| 401 after sign-in | Wrong user or password; Jellyfin 12 needs the `Authorization: MediaBrowser` header, which EVO already sends |
| Library is empty | The first scan has not finished, or the folder is not mounted (check the `-v` paths) |

## Cleaning up

```
docker rm -f jellyfin-test
```

The config and cache folders stay on disk. Delete them to start from a fresh
setup wizard.
