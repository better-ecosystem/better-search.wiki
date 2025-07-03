# ⚙️ Configuration Guide (openers.toml)

better-search uses a simple `openers.toml` file to manage how apps and files are launched.

By customizing it, you can:

   - Define app directories to be scanned

   - Assign custom openers for file extensions

## 📁 Location

run these command to create a config dir with a `openers.toml`

```zsh
mkdir -p ~/.config/search
touch ~/.config/search/openers.toml
```

## 🧠 Structure

### [app_dirs]

Specifies the folders where .desktop files are searched for launching GUI apps.

```ini
[app_dirs]
paths = [
  # make sure both the directories exist or app wont work
  "/usr/share/applications",
  "~/.local/share/applications"
]
```

### [openers]

Maps file extensions to commands used to open them.

```ini
[openers]
png = "imv {file}"
jpg = "imv {file}"
pdf = "firefoxr {file}"
mp4 = "mpv {file}"
```

## Example
- Heres a copypastable example config for you

```ini
[openers]
# dont change "{file}"
png = "imv {file}"
jpg = "imv {file}"
pdf = "firefoxe {file}"
mp4 = "mpv {file}"

[app_dirs]
paths = [
  "/usr/share/applications" # you can add more with a ","
]
```

## ✅ Notes
- If a file extension isn’t listed, the default xdg-open is used.
