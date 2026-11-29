# Premiere Time Tracker

CEP Extension for Adobe Premiere Pro 2025 (25.5+) to track time spent on each project.

## ✨ Features

- ⏱️ **Automatic tracking** - Detects project open/close
- 📊 **CSV export** - Exports data with 14 formatted columns
- 🔄 **Multi-sessions** - Each opening creates a new entry
- 📁 **Project name** - Automatically extracts the project folder name
- 🔀 **Optional merge** - Merges sessions from the same day
- ⏸️ **Auto-pause** - Automatic pause after X minutes of inactivity
- 🌐 **Multilingual** - Interface available in Deutsch, English, Español, Français, Italiano, Português (Brasil), Русский, 日本語, 简体中文
- 💾 **Persistent storage** - Data saved in `Application Support` (Mac) or `AppData` (Win)
- 🔄 **Auto-save** - Saves every 30 seconds during tracking
- 🐛 **Debug logs** - Built-in log panel to diagnose issues
- 💼 **CSV config import/export** - Save and reuse CSV column mapping on another computer
- 🧩 **CSV presets** - Save named column setups and load them from an alphabetical dropdown
- 🎨 **Premiere theme colors** - Panel colors follow the current Premiere Pro appearance
- 🔗 **Version shortcut** - Click the version badge to open the Time Tracker product page

## 📦 Installation

### macOS

1. Open Terminal.
2. **Easiest method (recommended):** drag and drop `install_mac.sh` into the Terminal window, then press Enter.
3. **Manual method (command line):** run:
   ```bash
   cd /path/to/PremiereTimeTracker
   chmod +x install_mac.sh
   ./install_mac.sh
   ```
   The installer enables CEP debug mode for CSXS 11 and CSXS 12 so the extension can load in supported Premiere Pro versions.

4. Restart Adobe Premiere Pro

5. Open: **Window > Extensions > Time Tracker**

### Windows

1. Double-click on `install_windows.bat`

2. Restart Adobe Premiere Pro

3. Open: **Window > Extensions > Time Tracker**

## 🚀 Usage

### Tracking
1. Open the extension in Premiere Pro
2. Tracking starts automatically when a project is open
3. Time is displayed in green when tracking is active
4. Data is automatically saved every 30 seconds

### CSV Export
1. Click the **Export** button
2. A CSV file is saved to the Desktop

### Export format
| Column | Content |
|--------|---------|
| A-N | **Customizable** - Configure each of the 14 columns in Settings |

### Column Options
- Empty
- Date (MM/DD/YYYY)
- Date (DD/MM/YYYY)
- Open Time
- Close Time
- Duration
- Platform
- Project Name
- Project Path
- Fixed Text (Custom value)

### Settings
- **Merge same day**: Groups sessions of the same project on the same day
- **Auto-pause**: Pauses tracking after X minutes of inactivity
- **Auto-pause notice**: A modal notification is shown at timeout; clicking OK resumes tracking immediately
- **Timeout**: Delay before auto-pause (default: 30 min)
- **Language**: Deutsch, English, Español, Français, Italiano, Português (Brasil), Русский, 日本語, 简体中文
- **CSV Columns**: Customize the content of the 14 export columns
- **Localized labels**: CSV column type options and Debug Logs labels follow the selected language
- **CSV Config Import/Export**: Save the current column setup to JSON and import it on another machine
- **CSV Presets**: Save the current setup with a custom name and load presets sorted alphabetically
- **Debug Logs**: Displays the log panel to diagnose issues

## 📁 Data storage

Data is stored in a persistent JSON file:
**macOS:** `~/Library/Application Support/PremiereTimeTracker/timeTracker_data.json`
**Windows:** `%APPDATA%\PremiereTimeTracker\timeTracker_data.json`

This file contains all sessions and settings, and is not deleted during Premiere Pro updates.

## 🔧 Uninstallation

### macOS
```bash
rm -rf "$HOME/Library/Application Support/Adobe/CEP/extensions/PremiereTimeTracker"
```

### Windows
```cmd
rmdir /s /q "%APPDATA%\Adobe\CEP\extensions\PremiereTimeTracker"
```

## 📝 Compatibility

- Adobe Premiere Pro 2025 (25.5+)
- macOS & Windows

---
## Licence

Copyright © 2026 CyrilPlugin. All rights reserved.

This plugin is proprietary software. Authorised users may use it for personal
and commercial projects, including paid client work. Sharing, redistributing,
reselling or publishing renamed or modified copies requires prior written
permission, subject to mandatory legal rights. These restrictions do not apply
to your own creative output. Third-party components keep their own licences.
See [LICENSE.txt](LICENSE.txt) for the full terms in English and French.

## 📜 Changelog

### 1.3.3 — October 21, 2026
- Fixed project detection in Premiere installations where ExtendScript does not provide the JSON API.
- Ensured the macOS installer always uses Unix line endings.

### 1.3.2 — July 28, 2026
- The panel now follows the Premiere Pro appearance for a more consistent workspace.
- Click the version badge to open the Time Tracker product page.

### 1.3.0
- Added CSV configuration import/export to reuse setups across machines.
- Added named CSV presets with alphabetical preset selector.
- Added multilingual UI support: Deutsch, English, Español, Français, Italiano, Português (Brasil), Русский, 日本語, 简体中文.
- Localized CSV column type labels and Debug Logs labels.
- Improved CSV type dropdown behavior in constrained panel space.
- Improved settings readability with larger typography.
- Improved auto-pause behavior to prevent repeated notifications.
- Added/normalized additional CSV date formats (`MM/DD/YYYY` and `DD/MM/YYYY`).

### 1.2.0
- Added and stabilized in-app GitHub update checking system.

### 1.1.3
- Fixed auto-pause alert loop issue.

### 1.1.2
- Added persistent data storage across Premiere versions.

### 1.1.1
- Release packaging and installer updates.
