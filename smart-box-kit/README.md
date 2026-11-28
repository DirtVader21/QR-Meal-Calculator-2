# Smart box kit (CleanYourTV, glass design)

Upstream: https://github.com/Gathin23/cleanyourtv
Chosen design: **glass / dock-glass** (frosted dock row, glow in each app's colour).

This must be run from a computer on the same Wi-Fi as the box. It needs ADB access to the box.

## 1. On the box (once)
Settings > Device Preferences > About > press OK on "Build" 7 times, then
Developer options > turn on USB debugging (and Network/ADB debugging if shown).
Works on Android TV / Google TV boxes. It does not work on Samsung Tizen, LG webOS, Roku or Fire TV.

## 2. On your computer
```bash
git clone https://github.com/Gathin23/cleanyourtv
cd cleanyourtv
export TV_HOST=<BOX_IP_ADDRESS>
```

## 3. Clean the box (let an agent do it)
Open Claude Code in the cloned `cleanyourtv` folder and paste the prompt from `PROMPT.md`
with `<MODEL NAME HERE>` replaced by your box's model. It backs up first, only disables
packages (never uninstalls) and asks before touching anything you use.

## 4. Apply the design
```bash
tools/theme.sh themes/dock-glass     # frosted dock row, no wallpaper of its own
# or, with a wallpaper behind the glass:
tools/theme.sh themes/glass
tools/theme.sh --reset               # back to the built-in look
```
Tweak the dock apps by copying the theme folder outside the repo and editing `dock_apps`
in its `config.json`, then pushing that folder with `tools/theme.sh`.

## 5. Undo anything
```bash
tools/restore.sh
```

## Your custom design (`my-theme/`)
Dock-glass base plus the cinematic top shelf: when the selector is on an app, its artwork
fills the top of the screen with a large name. Near-black background with the glow in the
focused app's colour. Dock: Netflix, YouTube, HBO Max, Spotify.
```bash
TV_HOST=<BOX_IP> tools/theme.sh /path/to/smart-box-kit/my-theme
```
