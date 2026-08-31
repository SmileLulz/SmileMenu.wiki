
## 🧩 Start the daemon

```sh
smilemenu --daemon # OR --daemon &
```


## 🧩 Run normal application launcher

```sh
smilemenu
```


## 🧩 `-p, --prompt <text>`

Show a prompt text next to or above the search bar.

Example:

```sh
smilemenu -p Apps # Or "My Apps"
```


## 🧩 `--pp, --prompt-position {top,entry,hidden}`

Positions the prompt text. Entry by default.

Examples:

```sh
smilemenu -p "My Apps" --prompt-position top

smilemenu -p "My Apps" --prompt-position entry

smilemenu -p "My Apps" --prompt-position hidden
```


## 🧩 `--ph, --placeholder <text>`

Overrides the default placeholder text of the search bar.

Example:

```sh
smilemenu --placeholder "Search Apps..."
```


## 🧩 `-w, --width <pixels>`

Overrides the window width.

Example:

```sh
smilemenu --width 700
```


## 🧩 `--ntf, --no-text-field`

Disables the search bar.


## 🧩 `--mi, --max-items <count>`

Set custom max visible items (list height).

Example:

```sh
smilemenu --max-items 10
```


## 🧩 `--gc, --gen-config`

Generates default config file (`~/.config/smilemenu/config.json`).


## 🧩 `--gt, --gen-theme`

Generates default theme file (`~/.config/smilemenu/theme/Main.qml`).


### 🧩 `-c, --config <path>`

Overrides config file. Can be also used for generating config files with custom name and path.

Examples:

```sh
# Use a different config
smilemenu --config ~/.config/smilemenu/new-config.json

# Generate a config with custom name and path
smilemenu --gen-config --config ~/Documents/another-config.json
```


## 🧩 `-t, --theme <path>`

Overrides theme file. Can be also used for generating theme files with custom name and path.

Examples:

```sh
# Use a different theme
smilemenu --theme ~/.config/smilemenu/theme/new-theme.qml

# Generate a config with custom name and path
smilemenu --gen-theme --theme ~/Documents/another-theme.qml
```


## 🧩 `--dcache {app,all}`

Delete cache; either for desktop shortcuts' cache or all cache.

Examples:

```sh
# Deletes just the desktop shortcuts' cache (~/.cache/smilemenu/apps_cache.json)
smilemenu --dcache app

# Deletes the entire cache directory (~/.cache/smilemenu/)
smilemenu --dcache all
```
