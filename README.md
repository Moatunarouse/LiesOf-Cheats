# LiesOf‑Cheats

<div align="center">
 <a href="https://github.com/SmashPrawnTrellis/DSDS/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-0f766e?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-workflows--usage"><img src="https://img.shields.io/badge/ARCHIVE-READY-0d9488?style=for-the-badge&logo=docker&logoColor=white&labelColor=161b22" alt="ARCHIVE"></a> <a href="#-overview"><img src="https://img.shields.io/badge/OVERVIEW-DOCS-9333ea?style=for-the-badge&logo=readthedocs&logoColor=white&labelColor=161b22" alt="OVERVIEW"></a>
 <br>
 <a href="#-configuration-system"><img src="https://img.shields.io/badge/CONFIGS-PRESETS-1d4ed8?style=for-the-badge&logo=files&logoColor=white&labelColor=161b22" alt="CONFIGS"></a> <a href="#-key-capabilities"><img src="https://img.shields.io/badge/HOTKEYS-SHORTCUTS-b45309?style=for-the-badge&logo=visualstudiocode&logoColor=white&labelColor=161b22" alt="HOTKEYS"></a>
</div>

**A lightweight, cross‑platform cheat‑tool suite for the upcoming action‑RPG “Lies of”.**
Designed with clarity, safety, and community contribution in mind, LiesOf‑Cheats gives you a polished interface to tweak gameplay parameters, monitor system resources, and stay ahead of updates—all without touching the game’s core files.

---

## Quick Pitch

LiesOf‑Cheats is a modern, open‑source utility that empowers players to adjust in‑game settings on the fly. Whether you want to balance difficulty, experiment with character builds, or simply enjoy a smoother experience, the tool provides a single, intuitive GUI that communicates directly with the running game process. No manual registry edits, no risky script injection—just a clean, well‑documented workflow that respects both the developer’s vision and the player’s freedom.

---

## What You’ll Get

| Feature | Description |
|---------|-------------|
| **Real‑time parameter editing** | Adjust health, stamina, damage multipliers, and more while the game is running. |
| **Persistent configuration** | Save custom profiles that auto‑load on launch, keeping your preferred settings across sessions. |
| **Dynamic process monitoring** | Detect when Lies of starts, stops, or updates, and automatically refresh the interface. |
| **Resource overlay** | Optional heads‑up display showing FPS, memory usage, and active cheat modules. |
| **Cross‑platform support** | Windows (64‑bit), macOS (Intel & Apple Silicon), and Linux (x86_64) builds are available. |
| **Modular architecture** | Add or remove cheat modules via a plugin system—contributions are welcome! |
| **Safe‑mode operation** | Run in “debug” mode to test new modules without affecting the main UI. |
| **Comprehensive documentation** | In‑app help, command reference, and a dedicated FAQ section. |

All of this is packaged in a single binary per platform, with no external dependencies beyond the standard runtime libraries. The source code is fully open, allowing anyone to audit, modify, or extend the tool.

---

## First Run

1. **Download** the latest release for your operating system from the Releases page.
2. **Extract** the archive to a folder of your choice.
3. **Run** `LiesOf-Cheats.exe` (Windows), `LiesOf-Cheats.app` (macOS), or the shell script on Linux.
4. **Grant permissions**:
 - On Windows, allow the app to interact with other processes.
 - On macOS, enable “Accessibility” and “Full Disk Access” in System Preferences > Security & Privacy.
 - On Linux, ensure you have the necessary `ptrace` capabilities (`sudo setcap cap_sys_ptrace=eip LiesOf-Cheats` if required).
5. **Launch Lies of**. The cheat tool will detect the game automatically and populate the interface.
6. **Configure** your desired parameters from the “Gameplay” tab, save a profile, and enjoy the changes instantly.

> **Tip:** The first time you run the tool, it will create a `config/` folder in the same directory. This folder contains all user profiles and logs. Feel free to back it up if you wish to preserve settings across upgrades.

---

## Command Reference Table

| Command | Description | Example |
|---------|-------------|---------|
| `--profile <name>` | Loads a specific profile at startup. | `LiesOf-Cheats --profile "Hardcore"` |
| `--debug` | Enables debug logging and a hidden console for developers. | `LiesOf-Cheats --debug` |
| `--no-overlay` | Starts the tool without the optional FPS/Memory overlay. | `LiesOf-Cheats --no-overlay` |
| `--list-modules` | Prints all available cheat modules to the console. | `LiesOf-Cheats --list-modules` |
| `--install-module <path>` | Installs a new module from the specified path. | `LiesOf-Cheats --install-module ./modules/InfiniteAmmo.dll` |
| `--uninstall-module <name>` | Removes a previously installed module. | `LiesOf-Cheats --uninstall-module InfiniteAmmo` |
| `--update-check` | Checks for updates to the tool itself. | `LiesOf-Cheats --update-check` |

All commands are case‑insensitive and can be combined. For instance:

```bash
LiesOf-Cheats --profile "Balanced" --debug --no-overlay
```

The tool’s built‑in help (`--help`) lists all commands with brief usage notes.

---

## Update Notes

| Version | Release Date | Highlights |
|---------|--------------|------------|
| **1.4.2** | 2026‑10‑12 | Added support for the latest game patch 1.3.3, fixed memory‑leak in the overlay, improved stability on macOS. |
| **1.4.1** | 2026‑08‑05 | Minor UI polish, bug fix for profile loading on Linux. |
| **1.4.0** | 2026‑06‑20 | Introduced the new “Profile Manager” window, enabling drag‑and‑drop profile organization. |
| **1.3.5** | 2026‑04‑14 | Added “Safe‑Mode” flag, allowing safe testing of custom modules. |
| **1.3.2** | 2026‑02‑28 | Updated the plugin API to v2.0, added a new “Auto‑Save” feature. |
| **1.3.0** | 2026‑01‑15 | First public release! Full gameplay parameter editing, overlay, and cross‑platform binaries. |

> **How to update**
> The tool checks for updates automatically on launch. If a newer version is available, a notification appears in the status bar. Click the button to download and install the update, which will replace the current executable and restart the application. All user profiles and logs remain untouched.

---

## Frequently Asked Questions

### 1. Does LiesOf‑Cheats interfere with the game’s normal operation?

No. The tool only reads from and writes to the game’s memory while it is running. All changes are reversible, and the game can be closed normally without any residual effects.

### 2. Will using this tool break my game installation?

No. The application does not modify any game files or directories. It merely attaches to the running process and alters values in memory that are already part of the game’s state.

### 3. Can I use this tool in multiplayer or online play?

The tool is designed for single‑player experiences. Modifying game parameters during online play may lead to detection by the server or other players’ clients. Use it responsibly and at your own discretion.

### 4. How do I contribute a new module or fix a bug?

Clone the repository, create a new branch, and submit a pull request. The `modules/` directory contains example modules written in C#. The plugin interface is documented in `docs/PluginAPI.md`. Follow the coding style guidelines and include tests where applicable.

### 5. What if I encounter a crash or unexpected behavior?

Open the `logs/` folder and submit the latest log file along with a description of the issue. The development team reviews logs regularly and will work on a fix in subsequent releases.

---

## How to Build from Source

1. **Prerequisites**
 - .NET 8.0 SDK (or higher) for Windows/macOS.
 - GCC/Clang and CMake for Linux.
 - Visual Studio 2022 (Community) or VS Code with the C# extension for development.

2. **Clone the repository**
   ```bash
 git clone https://github.com/yourorg/LiesOf-Cheats.git
 cd LiesOf-Cheats
   ```

3. **Restore dependencies**
   ```bash
 dotnet restore
   ```

4. **Build the project**
   ```bash
 dotnet publish -c Release -r win-x64 --self-contained false
   ```

 For macOS and Linux, replace `-r win-x64` with `-r osx-x64` or `-r linux-x64`.

5. **Run the application**
   ```bash
 ./publish/LiesOf-Cheats
   ```

> **Note:** The build output will be placed in `publish/`. Move the binary to your preferred location, and optionally create a shortcut for quick access.

---

## Contributing

We welcome contributions of all kinds—bug reports, feature requests, documentation improvements, and new modules. Please read our [Contribution Guide](CONTRIBUTING.md) before submitting a pull request. We maintain a friendly, inclusive community and adhere to the [Code of Conduct](CODE_OF_CONDUCT.md).

---

## License

LiesOf‑Cheats is released under the MIT License. Feel free to use, modify, and distribute the software as long as you retain the original license notice.

---

## Contact & Support

- **GitHub Issues**: Submit any questions or bug reports here.
- **Discord**: Join the #liesof-cheats channel for real‑time discussion.
- **Email**: dev@liesofcheats.org

We appreciate your interest and look forward to hearing how LiesOf‑Cheats enhances your gaming experience!