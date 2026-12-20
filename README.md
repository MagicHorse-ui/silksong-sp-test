# Hollow Knight: Silksong test build for Knulli handhelds

An unofficial **test build** of [Osbornejmb's Silksong port](https://github.com/Osbornejmb/silksong-port-r36s) (v0.1.0-alpha.6), changed for handhelds with 1 GB of memory, such as the Anbernic RG SP on Knulli.

**Download:** [silksong.zip](https://github.com/MagicHorse-ui/silksong-sp-test/releases/download/test-sos1p/silksong.zip) (83.8 MB), sha256 `4ded890496b7a89a175a4e5b15fb329d73e09e881256dcd10f3a5455905820f4`

**There are no game files in it.** You need your own Linux copy of the game.

## What's changed from alpha.6
- **Silksong 1.1 (Sea of Sorrow) works.** The setup reads the game's Unity version and uses the matching player (6000.0.61f1 for 1.1, from portmaster-unity's Hollow Knight release). GOG's Linux 1.0 should still work but wasn't set up with this build.
- **Setup heat control:** when the handheld gets warm, the first-run conversion moves to fewer cores, and pauses at 67 °C.
- **Heat cap while playing:** the CPU's top speed is only ever *lowered*, never raised: 1200 MHz on battery, 1008 MHz from 66 °C, 792 from 67, 480 from 68 (on a charger 1008 MHz, 792 from 67, 480 from 68). The GPU is held at 240 MHz.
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
- Game 1.1 on battery (High Halls, Greymoor/Halfway): peak 67.1-67.5 °C, 13-24 fps over 4 minutes counting loads. Saves load in 53-55 s, and room changes take 12-35 s (Greymoor is the slowest).
- Game 1.1 on the charger (same places): peak 65.9-67.0 °C, 10-20 fps counting loads. Saves load in 56-72 s, and room changes take 10-42 s.
- Greymoor/Halfway is slow on 1 GB devices (10-13 fps counting loads); High Halls is about 20-24.

If something goes wrong, please send `log.txt`, `zram.log` and `patchlog.txt` from `ports/silksong/`, with your device, firmware and where in the game it happened.

## Credits and licences
- Port: [Osbornejmb](https://github.com/Osbornejmb/silksong-port-r36s) (MIT, see `LICENSE`)
- Runtime: [wild1walker/portmaster-unity](https://github.com/wild1walker/portmaster-unity) (MIT, see `LICENSE.portmaster-unity`)
- Changes in this build: made with Claude (Anthropic's AI).

Not affiliated with Team Cherry or Unity Technologies.
