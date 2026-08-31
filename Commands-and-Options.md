## 🧩 Usage

```sh
smilemenu [options]
```

<br></br>

## 🧩 Options and Arguments

| Option / Argument   | Short Form | Accepts Value        | Description                                  |
| ------------------- | ---------- | -------------------- | -------------------------------------------- |
| `--help`            | `-h`       |                      | Displays help on commandline options.        |
| `--help-all`        |            |                      | Displays help, including generic Qt options. |
| `--daemon`          |            |                      | Run the daemon                               |
| `--prompt`          | `-p`       | `<text>`             | Set a custom prompt                          |
| `--prompt-position` | `--pp`     | `{entry,top,hidden}` | Prompt position (top, entry, hidden)         |
| `--placeholder`     | `--ph`     | `<text>`             | Set placeholder text                         |
| `--provider`        |            | `<script/path>`      | Use a provider script                        |
| `--field`           |            | `<field>`            | Set fields as custom modes (can be repeated) |
| `--width`           | `-w`       | `<pixels>`           | Set custom window width                      |
| `--no-text-field`   | `--ntf`    |                      | Hide the text field                          |
| `--max-items`       | `--mi`     | `<count>`            | Set max visible items                        |
| `--gen-config`      | `--gc`     |                      | Generate config file                         |
| `--gen-theme`       | `--gt`     |                      | Generate QML theme file                      |
| `--config`          | `-c`       | `<file/path>`        | Use custom config file                       |
| `--theme`           | `-t`       | `<file/path>`        | Use custom QML theme file                    |
| `--dcache`          |            | `{app,all}`          | Delete cache: 'app' or 'all'                 |
