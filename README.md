# OOTP 27 FOX Live

**Bring a broadcast-style baseball experience to Out of the Park Baseball 27.**

![Version](https://img.shields.io/badge/version-1.8.2_beta-blue)
![Platform](https://img.shields.io/badge/platform-Windows-blue)
![Game](https://img.shields.io/badge/game-OOTP_27-green)
![Language](https://img.shields.io/badge/support-English%20%7C%20Korean-orange)

[한국어 안내 (Korean README)](README_KO.md)

## Overview

OOTP 27 FOX Live is an unofficial, fan-made broadcast graphics overlay inspired by FOX baseball broadcasts.

It transforms the default in-game interface into a more immersive television-style presentation while preserving the original gameplay experience.

## Screenshots

![Gameplay Preview](screenshots/gameplay.webp)

## Features

### Broadcast Scorebug

- FOX-inspired scoreboard design
- Dynamic MLB team colors and logos
- Live scores, inning, ball-strike count, outs, and baserunners
- Current pitcher, pitch count, batter, batting order, and batting average

### Live Pitch Graphics

- Pitch type and velocity display
- MPH and KM/H support
- Flame effect for pitches reaching 97 MPH or 156 KM/H

### Dynamic Player Cards

- Player portraits and team-specific colors
- Batter jersey numbers
- Season statistics and today's performance
- Key player ratings and matchup ratings
- Pitcher stamina indicator
- Role-specific pitching records: W-L, W-HLD, or W-SV when the required data is available

### Lineup Graphics

- Team-colored starting lineups
- Current batter highlighting
- Player positions and season statistics
- Home and away team identification

### Language Support

- English OOTP interface
- Korean OOTP interface
- English broadcast graphics across both supported languages

## Download

Download the latest version from the [GitHub Releases](../../releases) page.

**Current version:** v1.8.2 Beta

## Installation & Quick Start

1. Download `OOTP27-FOX-Live-v1.8.2-beta.zip` from the Releases page.
2. Extract all files into a folder of your choice.
3. Launch Out of the Park Baseball 27.
4. Double-click `Start.cmd` to compile and launch the overlay.
5. Enter a game in OOTP 27.

No modification of the original OOTP 27 game files is required.

For detailed instructions, keyboard shortcuts, and troubleshooting, refer to the included documentation:

- `Readme-EN.txt` — English user guide
- `Readme-KO.txt` — Korean user guide

## Updating

Download the latest release, extract it into a new folder, and close the previous overlay before launching the new version.

## Keyboard Shortcuts

| Shortcut | Function |
|---|---|
| Ctrl + Alt + B | Toggle entire overlay |
| Ctrl + Alt + L | Toggle lineup graphics |
| Ctrl + Alt + C | Toggle player cards |
| Ctrl + Alt + S | Capture screenshot |
| Ctrl + Alt + M | Reposition scoreboard |
| Ctrl + Alt + Q | Exit overlay |

## Optional CSV Data

Exporting CSV data from your OOTP save enables additional pitcher statistics and role-specific records.

Without the required data, pitcher cards fall back to standard win-loss records.

The overlay automatically searches for the most recently saved league. A custom league path can also be specified using `SavePath.txt`.

## System Requirements

- Windows 10 / 11
- Out of the Park Baseball 27 (OOTP 27)
- .NET Framework with C# compiler support
- English or Korean game interface

## Display Compatibility

The overlay was developed and tested using a game window area of **2880 × 1659 pixels**.

Other resolutions and Windows display scaling settings may cause incorrect positioning, alignment, or data detection.

Universal resolution support is not yet available.

## Beta Notice

This is an early public beta release (v1.8.2).

Compatibility with all PC configurations and game settings has not yet been verified. Bugs and unexpected behavior may occur.

Community feedback and bug reports are greatly appreciated.

## Known Limitations

This project is currently in public beta.

- Developed around a 2880 × 1659 game area and a specific widget layout.
- Other resolutions and UI scaling settings are not fully supported.
- Screen-based data recognition may occasionally produce incorrect or missing information.
- Custom teams, fonts, and layouts may affect recognition accuracy.
- Korean box score parsing is not currently supported for supplemental pitching records.
- Compatibility across different Windows configurations is still being tested.

## Privacy

Game information is processed locally on your computer. The overlay does not require an online account or cloud-based processing.

## Feedback and Bug Reports

Please use the GitHub Issues tab to report bugs or suggest improvements.

When reporting an issue, include your game language, screen resolution, UI scaling, and a screenshot if possible.

## License

OOTP 27 FOX Live is free for personal, non-commercial use.

- Personal use and private modifications are permitted.
- Redistribution and commercial use require prior written permission.
- Sharing links to the official repository and releases is encouraged.

For full terms and conditions, see the [LICENSE](LICENSE) file.

## Disclaimer

This is an unofficial fan-made project. It is not affiliated with or endorsed by FOX Sports, Major League Baseball, or Out of the Park Developments.

All third-party trademarks and branding belong to their respective owners.

## Development

Created as a personal project by chrisshin1236, with AI-assisted development.
