
## [raindrop](https://github.com/zardoru/raindrop)

[Using as previewer](https://github.com/zardoru/raindrop/wiki/Using-as-previewer) - raindrop Wiki

You don't have to copy `config.ini` and `GameData` folder to where BmsONE is installed.
Instead make sure that Working Directory is set `$(exedir)`.

| property | recommended value |
|-----------:|:------------|
| Program Path | path to `raindrop.exe` |
| Working Directory | `$(exedir)` |
|  Play from Beginning | `-p -i "$(filename)" -A` |
|  Play from Here | `-p -i "$(filename)" -m $(measure) -A` |
|  Stop | `-S` |


## [Pulsus](https://github.com/GoaLitiuM/Pulsus)

| property | recommended value |
|-----------:|:------------|
| Program Path | path to `Pulsus.exe` |
| Working Directory | `$(exedir)` |
|  Play from Beginning | `"$(filename)" --autoplay` |
|  Play from Here | `"$(filename)" --measure $(measure) --autoplay` |
|  Stop | (N/A) |

`--autoplay` argument above may change Pulsus's `settings.json` and make normal playing impossible.
Then find `"assistMode": "Autoplay"` in `settings.json` and replace it with `"assistMode": "Disabled"`.


## [beatoraja](https://github.com/exch-bms2/beatoraja)

First make an executable file with launch4j.

| property | recommended value |
|-----------:|:------------|
| Program Path | path to the generated executable |
| Working Directory | `$(exedir)` |
|  Play from Beginning <br> Play from Here | `-a "$(filename)"` (auto-play) <br> `-r "$(filename)"` (replay data 1) <br> `-p "$(filename)"` (practice) |
|  Stop | (N/A) |

