# Steam Workshop Downloader Script (SWDS)
SWDS is a Bash script that uses SteamCMD to download Workshop items from a list automatically, and uses Zenity to provide GUI prompts when launched without arguments.

As of version 2.6.0 (12/21/2026), this project is AI-assisted, using Gemini (via Antigravity). Might get other AIs involved if needed.

# Requirements
* Bash (4.0+)
* SteamCMD
* Zenity
* `curl`
* `sha256sum` and `realpath` (GNU coreutils)
* `jq` (required for `manifest.json` verification and declarative extensions; if omitted, SWDS falls back to legacy behavior)
* A writeable home directory with `.config`, `.local/share`, and `.cache` directories (respects `XDG_CONFIG_HOME` for the config file)

# Installation
* Download `steam-ws-download`
* Place it somewhere on your PATH
* Make it executable (`chmod +x steam-ws-download`)

# Configuration
On first run, SWDS automatically creates `~/.config/steam-ws-download/config` (or `$XDG_CONFIG_HOME/steam-ws-download/config`) in a plain `KEY=VALUE` format (it is never sourced as a shell script):

```ini
# Automatically fetch updated manifests and extensions from the configured repository
AUTO_UPDATE_EXTENSIONS=true

# Base raw URL for extensions (works with GitHub, GitLab, Gitea, self-hosted, etc.)
EXTENSIONS_BASE_URL=https://raw.githubusercontent.com/Peppernose145/swds-extensions/main

# Optional local directory containing manifest.json and/or extensions/game-<AppID>.sh
# When set, overrides EXTENSIONS_BASE_URL
EXTENSIONS_DIR=

# Root directory where Workshop downloads and extension outputs are saved
OUTPUT_DIR=~/Downloads/SteamWorkshop

# Keep SteamCMD's appworkshop_<AppID>.acf metadata after extensions clean up empty dirs
KEEP_STEAM_CACHE=false
```

### Custom extension repositories (any Git host)
`EXTENSIONS_BASE_URL` (or `--extensions-url`) accepts any raw base URL serving `manifest.json` and/or `extensions/game-<AppID>.sh`, for example:
* GitHub: `https://raw.githubusercontent.com/<user>/<repo>/<branch>`
* GitLab: `https://gitlab.com/<user>/<repo>/-/raw/<branch>`
* Gitea / Forgejo / self-hosted: `https://git.example.com/<user>/<repo>/raw/branch/<branch>`

### Extension trust & approval
* Extensions from the first-party repository (`Peppernose145/swds-extensions`) update atomically with SHA-256 verification against `manifest.json` and run automatically.
* **Declarative extensions** (defined in `manifest.json`) only perform restricted, path-checked file operations (no arbitrary command execution) and run safely from any source.
* **Script extensions** from a custom URL (`--extensions-url` / custom `EXTENSIONS_BASE_URL`) or local directory (`--extensions-dir` / `EXTENSIONS_DIR`) are checked against `~/.local/share/steam-ws-download/trusted_extensions`:
  * **Interactive / wizard mode:** Prompts with the source path and SHA-256 checksum. Approved checksums are cached so you are only re-prompted if the script changes.
  * **Headless mode** (all of user, game, and workshop IDs supplied via CLI, or non-interactive with no display): Refuses untrusted scripts, logs the SHA-256 checksum to stderr, and leaves the runtime downloads directory untouched.

# Usage
You can run `steam-ws-download` without any arguments and it will prompt you for any required information.

## GUI Wizard
Here are the instructions for each window of the GUI:
### Steam Login
Enter your username and password and click OK. Alternatively, if you are already signed into SteamCMD, you only need to enter your username. If you want to download anonymously, type `anon` or `anonymous` into the username field and leave the password field blank.
### Game AppID
Enter the AppID of your game. You can find this in the URL of the game's store page: `store.steampowered.com/app/<AppID>/gamename`
### Workshop Items
Enter the Workshop IDs into a list delimited by spaces or newlines. It is easiest to read with one ID per line. You can get the Workshop ID in the URL of the Workshop item's page: `steamcommunity.com/sharedfiles/filedetails/?id=<Workshop ID>`

## Command-line options
Usage: `steam-ws-download [Options]`
* `-h|--help` Show a help message and exit.
* `-a|--anon|--anonymous` Login anonymously, equivalent to `--user anon`
* `-u|--user <name>` Login with this username
* `-p|--password <password>` Use this password when logging in. You must use `--user` BEFORE `--password`. Does not work with anonymous user. *(Note: passing passwords on the CLI exposes them in shell history and process listings; prefer cached SteamCMD logins when possible.)*
* `-g|--game <AppID>` Use this AppID.
* `-w|--workshop-items|--wsitems <Workshop item list>` String list of Workshop IDs from the command-line
* `-f|--file <file>` Path to a file containing a list of Workshop IDs
* `-v|--debug` Print debug output
* `--clear-cache` Clear SWDS cache, if any
* `-n|--no-extensions` Prevents extensions from running
* `-o|--no-updates` Prevents extensions from being downloaded or updated
* `--extensions-url <base_url>` Raw base URL for a custom extensions repo (any Git host)
* `--extensions-dir <path>` Path to a local extensions directory
* `-d|--dry-run` Shows you what will be done, but doesn't actually do it
