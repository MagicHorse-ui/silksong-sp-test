# Hollow Knight: Silksong test build for Knulli handhelds

An unofficial **test build** of [Osbornejmb's Silksong port](https://github.com/Osbornejmb/silksong-port-r36s) (v0.1.0-alpha.6), changed for handhelds with 1 GB of memory, such as the Anbernic RG SP on Knulli.

**Download:** [silksong.zip](https://github.com/MagicHorse-ui/silksong-sp-test/releases/download/test-sos1m/silksong.zip) (83.8 MB), sha256 `5debbab7172956334c84890733f3760d52b9a40d39902b91f12630304337afea`

**There are no game files in it.** You need your own Linux copy of the game.

## What's changed from alpha.6
- **Silksong 1.1 (Sea of Sorrow) works.** The setup reads the game's Unity version and uses the matching player (6000.0.61f1 for 1.1, from portmaster-unity's Hollow Knight release). GOG's Linux 1.0 should still work but wasn't set up with this build.
- **Setup heat control:** when the handheld gets warm, the first-run conversion moves to fewer cores, and pauses at 67 °C.
- **Heat cap while playing:** the CPU's top speed is only ever *lowered*, never raised: 1200 MHz on battery, 1008 MHz from 66 °C, 792 from 67, 480 from 68 (on a charger 1008 MHz, 792 from 64, 480 from 67). The GPU is held at 240 MHz.
- **Faster loads on 1 GB devices:** swappiness 100 and less card read-ahead while the game runs.
- **Screen fix:** if the game is killed, the screen layout is put back (a killed game could leave the frontend black).

Every change is undone when the game exits, and also within about a second if it's killed.

## Install
1. Unzip `silksong.zip` into your `ports` folder.
2. Get the Linux files. Steam (current 1.1.33404): in the Steam console run `download_depot 1030300 1030303`, then copy everything in `steamapps/content/app_1030300/depot_1030303/` into `ports/silksong/gamedata/`. Keep another copy somewhere else, because the setup uses up these files.
3. Have about 26 GB free on the card (the game is ~10 GB of it).
4. Open the game from Ports. The first start converts the game (about 2 hours on an RG SP). If it's interrupted, it carries on next time.

Back up `ports/silksong/data/` (saves) first. 1.0 saves load in 1.1; 1.1 saves don't go back.

## What has been tested
On an Anbernic RG SP (Knulli):
- A fresh 1.1 setup finished in about 2 hours (peak 64.4 °C), and a Sea of Sorrow save loaded.
- Three battery runs (High Halls twice, Greymoor/Halfway): peak 65.8-67.2 °C, 14-23 fps over 4 minutes counting loads. Saves load in 39-54 s, and room changes take 6-22 s.

If something goes wrong, please send `log.txt`, `zram.log` and `patchlog.txt` from `ports/silksong/`, with your device, firmware and where in the game it happened.

## Credits and licences
- Port: [Osbornejmb](https://github.com/Osbornejmb/silksong-port-r36s) (MIT, see `LICENSE`)
- Runtime: [wild1walker/portmaster-unity](https://github.com/wild1walker/portmaster-unity) (MIT, see `LICENSE.portmaster-unity`)
- Changes in this build: made with Claude (Anthropic's AI).

Not affiliated with Team Cherry or Unity Technologies.
