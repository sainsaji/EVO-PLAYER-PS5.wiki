# Stremio addons in EVO Player

EVO Player can browse and play from **Stremio addons**, the same addons the
Stremio app uses. EVO does not search for or supply any content. What you can
watch depends on the addons you add.

**You do not need the Stremio app.** EVO is the player. The **Stremio** card in
EVO's provider list (called **Stremio Addons** in v0.12.5 and older) is where
you add addons and watch from them, all inside EVO.

## How addons work

An addon does one or more of these jobs:

| Kind | What it gives | Examples |
|---|---|---|
| **Catalog** | Lists of movies and shows to browse | Cinemeta, Streaming Catalogs |
| **Details** | Seasons and episodes of a show | Cinemeta |
| **Stream** | The video links you play | Torrentio, AIOStreams, your own library addon |

To **browse** you need a catalog. To **play** you need a stream addon, and it
must give a normal web link (`https://...`), not a torrent.

EVO has **Cinemeta built in**, like the Stremio app. Shows always open into
seasons and episodes. While none of your addons has lists of its own (for
example you only added Torrentio), Cinemeta's **Popular** and **Featured**
lists are shown so there is something to browse; once you add a catalog addon,
its lists take their place. (Needs an EVO Player release newer than v0.12.5.)

## Add an addon

1. Get the addon's address. It ends in `manifest.json`, for example
   `https://torrentio.strem.fun/manifest.json`. A `stremio://...` link from an
   addon's website works too.
2. In EVO's provider list, highlight **Stremio**:
   - no addons yet: press **X**;
   - already has addons: open it and press **OPTIONS** (the button bar says
     **Add & manage addons**), then choose **Add addon**.
3. Type the address and confirm. Typing a long address with the controller is
   slow: the keyboard shows a phone address (for example
   `192.168.0.12:9780/input`). Open it on your phone and paste the address
   there instead.
4. The catalogs of your addons show up as tiles in **Stremio**.

Addons with settings (debrid key, quality filter) have a longer address. Set
them up on the addon's own website from a phone or PC, copy the address it
gives you, and type that one in EVO.

## Tutorial: a starter setup with two addons

This setup gives you movie lists to browse and a place for the video links.
It uses two free addons:

| Addon | Job | Address |
|---|---|---|
| **Torrentio** | Stream: finds the video links | `https://torrentio.strem.fun/manifest.json` |
| **Streaming Catalogs** | Catalog: Netflix, Disney+, HBO Max, Prime Video lists | `https://7a82163c306e-stremio-netflix-catalog-addon.baby-beamup.club/manifest.json` |

**Step 1: add Torrentio**

1. In EVO's provider list, go down to **Stremio** and press **X**. With no
   addons yet, the keyboard opens straight away (titled *Add a Stremio
   addon*).
2. Type `https://torrentio.strem.fun/manifest.json`, or open the phone address
   shown on the keyboard and paste it there.
3. Choose **DONE**. EVO opens Stremio and shows the **Popular** and
   **Featured** lists from the built-in Cinemeta.

**Step 2: add Streaming Catalogs**

1. Inside **Stremio**, press **OPTIONS** and choose **Add addon**.
2. Type or paste
   `https://7a82163c306e-stremio-netflix-catalog-addon.baby-beamup.club/manifest.json`
   and choose **DONE**.
3. You now see tiles for **Netflix**, **Disney+**, **HBO Max**, **Prime Video**
   and more. They replace the built-in Popular and Featured lists.

**Step 3: make it play**

The plain Torrentio address above only finds torrents, so movies will not play
yet: EVO says *"Only torrent links were found"*. Give Torrentio a debrid
service as shown in the next section (for example a TorBox key), then replace
plain Torrentio with your own address: **OPTIONS** → **Remove Torrentio**, then
**OPTIONS** → **Add addon** with the new address. Keep Streaming Catalogs as it
is.

## Torrentio: set up debrid first

Torrentio finds torrents, and EVO's player cannot play a torrent. Torrentio
turns them into normal links when you give it a **debrid service** (TorBox,
Real-Debrid, Premiumize, AllDebrid and others). Debrid services are paid.

1. On a phone or PC open `https://torrentio.strem.fun/configure`.
2. Under **Debrid provider** pick your service and paste its API key (you find
   it in your account on the debrid site).
3. Press **Install**, and copy the link instead of opening it. It looks like
   `stremio://torrentio.strem.fun/.../manifest.json`.
4. Add that link in EVO (see above). If you added plain Torrentio before,
   remove it first: **OPTIONS** → **Remove Torrentio**.

Without debrid, EVO shows: *"Only torrent links were found. Set up a debrid
service (TorBox, Real-Debrid) in the stream addon."*

## Catalog addons

A catalog addon (for example **Streaming Catalogs**, with Netflix, Disney+,
HBO Max lists) only gives the lists. Its titles play through your stream addon,
so add one of those as well. Shows open into seasons and episodes through the
built-in Cinemeta.

Some catalogs only work with a filter, such as a genre list that needs a genre
picked. EVO cannot show those yet, so they are left out.

## Play

1. Open a catalog tile, then a movie, or a show → season → episode.
2. Press **X**. EVO asks every stream addon and, if there are several links,
   lets you pick one.
3. The video plays in EVO's player with all its controls, audio tracks and
   subtitles.

## Remove an addon

In **Stremio**, press **OPTIONS** (**Add & manage addons**) and choose
**Remove** followed by the addon's name, for example **Remove Torrentio**.

## Nuvio

**Nuvio** in EVO uses the same addon engine, with the addons you installed in
Nuvio itself. Add or remove them with **OPTIONS** on **Nuvio** (**Add addon**,
**Remove addon**), or in Nuvio's web version (highlight **Nuvio** and press
**Triangle**).
See [Use Nuvio with EVO Player](Local-Nuvio).

## Troubleshooting

| What you see | What to do |
|---|---|
| My addons are gone after restarting EVO | Update EVO Player. v0.12.5 and older could not save the addon list, so it was lost at every restart |
| Nothing to browse after adding Torrentio | Update EVO Player. Older versions have no built-in Cinemeta, and Torrentio has no catalogs of its own |
| *"None of your addons gives streams"* | Add a stream addon such as Torrentio (with debrid) or AIOStreams. Catalog and subtitle addons give no video |
| *"Only torrent links were found"* | Set up debrid in the stream addon (see above) |
| A show opens to nothing | Update EVO Player. If it still happens, the catalog uses its own IDs that no addon can give details for |
| A tile says *"Could not load this addon"* | Check the address you typed. Open it in a browser on your phone: it must show text starting with `{` |
| A link is found but will not play | Pick another link from the list. Some hosts block players or need a login |

## Staying safe

Only add addons from sources you trust. An addon address with settings in it
can contain your debrid key. Do not share it.
