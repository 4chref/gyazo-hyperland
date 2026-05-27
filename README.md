# gyazo-wayland

Upload screenshots to Gyazo from Hyprland — one keybind, URL straight to your clipboard.

---

## What it does

- Select any area of your screen with `Super + G`
- Automatically uploads to your Gyazo account
- Copies the URL to your clipboard instantly
- Sends a desktop notification when done

---

## Requirements

- Arch Linux + Hyprland
- `yay` or `paru` (AUR helper)
- A free [Gyazo account](https://gyazo.com)

---

## Install

```bash
chmod +x gyazo-setup.sh
./gyazo-setup.sh
```

The script will handle everything — dependencies, token, keybind.

---

## Get your API token

1. Go to [gyazo.com/api](https://gyazo.com/api) and sign in
2. Create a new application
   - **Application name:** anything you like, e.g. `hyprland-gyazo`
   - **Callback URL:** `http://localhost`
3. Copy your **Access Token** and paste it when the script asks

---

## Dependencies installed automatically

| Package | Purpose |
|---|---|
| `grim` | Screenshot capture |
| `slurp` | Area selection |
| `wl-clipboard` | Wayland clipboard (`wl-copy`) |
| `curl` | Upload to Gyazo API |
| `libnotify` | Desktop notifications |
| `wl-clip-persist` *(optional)* | Keep clipboard alive after app closes |

---

## Usage

| Action | How |
|---|---|
| Take a screenshot & upload | `Super + G` |
| Run manually | `~/.local/bin/gyazo-wayland --screenshot` |

---

## How it works

1. `slurp` lets you draw a selection on screen
2. `grim` captures that area to a temp file
3. `curl` uploads it to the Gyazo API
4. The returned URL is copied to clipboard with `wl-copy`
5. A notification confirms the upload

---

## File locations

```
~/.local/bin/gyazo-wayland       # the launcher script
~/.config/gyazo-wayland.conf     # your API token (chmod 600)
~/.config/hypr/hyprland.conf     # keybind is added here
```

---

## Re-run setup

To change your token or reconfigure anything, just run the setup script again:

```bash
./gyazo-setup.sh
```

---

## License

MIT
