# Oceanside

A lightweight 16-bit pixel-art deep ocean theme for **T3 Code**, built on an **Ayu Dark / Light** foundation.

![Oceanside preview](./preview.png)

## Quick Install (copy & paste in terminal)

### Windows (PowerShell 5.1 & 7+)

```powershell
$t="$env:USERPROFILE\.t3\userdata\themes"; $tmp=Join-Path $env:TEMP "oceanside-t3"; Remove-Item $tmp -Recurse -Force -ErrorAction SilentlyContinue; git clone --depth 1 https://github.com/stillwithopeQAQ/oceanside.git $tmp; if ($LASTEXITCODE -eq 0) { New-Item -ItemType Directory -Force -Path $t | Out-Null; Copy-Item "$tmp\oceanside.json","$tmp\oceanside.png" $t -Force; Remove-Item $tmp -Recurse -Force; Write-Host "Oceanside installed! Open Settings -> Appearance and select Oceanside." }
```

### macOS / Linux (bash / zsh)

```bash
git clone --depth 1 https://github.com/stillwithopeQAQ/oceanside.git /tmp/oceanside-t3 && mkdir -p ~/.t3/userdata/themes && cp /tmp/oceanside-t3/oceanside.json /tmp/oceanside-t3/oceanside.png ~/.t3/userdata/themes/ && rm -rf /tmp/oceanside-t3 && echo "Oceanside installed! Open Settings -> Appearance and select Oceanside."
```

After running the command, open **T3 Code → Settings → Appearance** and select **Oceanside**.

## Highlights

- **Deep ocean atmosphere** — Crisp pixel-art underwater rays and surface waves layered cleanly behind a transparent chat canvas.
- **16-bit sea life** — Orca and hammerhead shark swimming together with a hollow pixel heart, plus blue and lilac jellyfish gliding gently at 60 FPS.
- **Twinkling doodle stars** — 5 unique hand-drawn-style pixel star sprites deduplicated via CSS custom properties.
- **Pixel `ilomilo` detail** — Subtle pixel-art icon replacing the folder icon in the top-right thread details card.
- **Ayu Dark & Light base** — Preserves readability, native typography, and full dark/light palette roles.
- **Ultra-lightweight & private** — Pure CSS + one 24 KB PNG, zero external requests, zero heavy backdrop blur, and automatic `prefers-reduced-motion` support.

## Palette (Dark)

| Color | Role |
| --- | --- |
| `#0B111A` | Deep canvas, composer & code blocks |
| `#102D42` | User message bubble & deep ocean water |
| `#78C6A3` | Send button, pixel heart & subtle borders |
| `#83D4F5` | Bioluminescent links & focus |
| `#CBA6F7` | Lilac accents & details card border |
| `#F38BA8` | Warm coral accent (`ilomilo`) |
| `#E6B450` | Ayu UI accent & terminal cursor |

## Manual Installation

Because this theme includes a background image (`oceanside.png`), copy **both** files side-by-side into your T3 Code themes folder:

- **Windows:** `%USERPROFILE%\.t3\userdata\themes\`
- **macOS / Linux:** `~/.t3/userdata/themes/`

Files to copy:
1. `oceanside.json`
2. `oceanside.png`

Then open **T3 Code → Settings → Appearance** and select **Oceanside**.

## License

MIT — see [LICENSE](./LICENSE).
