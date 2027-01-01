# aisleriot
[![Go Report Card](https://goreportcard.com/badge/github.com/philhanna/aisleriot)][idGoReportCard]
[![PkgGoDev](https://pkg.go.dev/badge/github.com/philhanna/aisleriot)][idPkgGoDev]

Displays statistics for Linux Aisleriot card games

## Usage
```
Usage: arstats [OPTION]...

Shows statistics for Aisleriot games played by the current user.

Options:
  -g, --game=GAMENAME	Name of game for which statistics are desired
                        (Default is most recently played game)
  -l, --list            List the names of all games played
      --todropbox       Copy the configuration to $DROPBOX/gnome-games/aisleriot
      --fromdropbox     Restore the configuration from $DROPBOX/gnome-games/aisleriot

Output includes:
  - Game name
  - Number of wins
  - Number of losses
  - Total games played
  - Best time
  - Average time
  - Worst time
  - Winning percentage
  - Number of wins to next higher percent
  - Number of losses to next lower percent
```
## Sharing statistics with Dropbox

Set `DROPBOX` to the absolute path of your local Dropbox folder. Close
Aisleriot before copying. On the first computer, run `arstats --todropbox`.
Once Dropbox has synced, run `arstats --fromdropbox` on the other computer.

Use each command on its own. It replaces the entire destination file,
including preferences and statistics. It does not merge game histories.
If the source is missing or empty, the destination is left untouched.
The local file is normally `$HOME/.config/gnome-games/aisleriot` on Linux.

## Installation
```bash
cd /tmp
git clone git@github.com:philhanna/aisleriot.git
cd aisleriot
go install cmd/arstats.go
```

[idGoReportCard]: https://goreportcard.com/report/github.com/philhanna/aisleriot
[idPkgGoDev]: https://pkg.go.dev/github.com/philhanna/aisleriot
