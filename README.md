# Hollow Knight: Silksong test build for Knulli handhelds

An unofficial **test build** of [Osbornejmb's Silksong port](https://github.com/Osbornejmb/silksong-port-r36s), changed for Knulli handhelds with 1 GB of memory, such as the Anbernic RG34XX-SP.

**Download:** [silksong.zip](https://github.com/MagicHorse-ui/silksong-sp-test/releases/download/test-h4/silksong.zip) (46.7 MB)

**There are no game files in it.** You need your own Linux copy of the game.

**Needs 1.0.30000.** Steam's current 1.1 (new Unity version) isn't supported yet. Get 1.0.30000 in the Steam console:

```
download_depot 1030300 1030303 7921642076658611197
```

## Install
1. Unzip `silksong.zip` into your `ports` folder.
2. Copy your Linux game folder into `ports/silksong/gamedata/`. Keep another copy somewhere else, because the setup changes the files.
3. Have about 24 GB free on the card.
4. Open the game from Ports. The first start sets everything up and takes a long time. If it is interrupted, it carries on next time.

Back up `ports/silksong/data/` if you already have saves there.

## What has been tested
- The previous build was set up from start to finish on an RG34XX-SP: 1 hour 49 minutes on battery, and the game started.
- This build only changes the heat control during setup. It has not been through a full setup yet.

If something goes wrong, please send `patchlog.txt` and `log.txt` from `ports/silksong/`.

## Credits and licences
- Port: [Osbornejmb](https://github.com/Osbornejmb/silksong-port-r36s) (MIT, see `LICENSE`)
- Runtime: [wild1walker/portmaster-unity](https://github.com/wild1walker/portmaster-unity) (MIT, see `LICENSE.portmaster-unity`)

Not affiliated with Team Cherry or Unity Technologies.
