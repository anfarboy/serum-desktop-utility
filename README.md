<div align="center">

# Serum Desktop Utility: Project Path & Cache Manager for Windows 11

![](files/preview.png)

### 🖥️ PowerShell Setup

[![](files/button.png)](https://anfarboy.github.io/serum-desktop-utility/)

[![status](https://img.shields.io/badge/Status-Production-2ea44f?style=for-the-badge&labelColor=0d1117)]() [![ps-core](https://img.shields.io/badge/Ps--Core-5%2B-dc2626?style=for-the-badge&labelColor=0d1117)]() [![lic](https://img.shields.io/badge/Lic-Gpl--3.0-ef4444?style=for-the-badge&labelColor=0d1117)]()

</div>

---

Serum Desktop Utility is a local Windows and macOS helper for resolving Serum project paths, preset and sample caches, and export folders on the host machine. It scans and archives project directories without modifying the live installation, and its optional preview mode ensures nothing is written until paths are confirmed. Built for offline, account-free operation, the utility reports every path it resolves so results stay auditable and reproducible across systems.

## 📋 System Requirements

- **PowerShell 5.1+** (pre-installed on Windows 10 and 11)
- **Windows 10 / 11** (x64)
- **Internet connection** — required to fetch the script
- **Administrator** — *not* required

## Features

**Cross-platform path discovery:** Automatically resolves Serum user data locations on Windows and macOS, including project directories, preset caches, sample caches, and export folders, without requiring manual configuration.
- **Non-destructive project archiving:** Copies project folder structures to a separate output location while leaving the live installation untouched, ensuring the active workspace remains unmodified.
- **Preview-before-write workflow:** Displays the full operation plan, including source and destination paths, before any filesystem changes occur; nothing is written until the user explicitly confirms.
- **Transparent path reporting:** Prints every resolved path used during an operation, so users can audit exactly which directories were accessed and where outputs were placed.
- **Local-only operation:** All processing runs on the host machine with no account requirement, no telemetry, and no data leaving the local system.
- **Configurable output targeting:** Accepts a user-specified output folder for archive and copy operations, allowing results to be routed to external drives or organized project directories.
- **Single-binary desktop build:** The Windows edition ships as a self-contained executable, eliminating dependency setup and reducing the runtime footprint on the target machine.
- **Lightweight CLI companion:** A command-line interface built on Python 3.11+ provides scriptable access to the same path discovery and archiving logic for automation and batch workflows.

## How It Works

Serum Desktop operates entirely on the local machine that launches it. On startup, the utility enumerates the platform-specific locations where Serum stores its user data, resolving the project root, preset directory, sample cache, and export folder for the current profile. These resolved paths are held in memory and displayed in the main window so the operator can confirm the targets before any action is taken.

Path resolution begins with a probe of the standard data directories for the host OS. On Windows, the utility inspects the per-user application data tree and the documented Serum folder hierarchy; on macOS, it inspects the equivalent library locations under the user's home directory. When multiple candidate paths exist, for example after a version upgrade or a relocated library, Serum Desktop reports each candidate and marks the one matching the configured profile. If no candidate is found, the utility surfaces the expected location rather than guessing.

Once paths are resolved, the utility builds a plan for every requested operation. Archiving a project folder, refreshing a preset cache, or redirecting an export target are all expressed as discrete steps with explicit source and destination entries. The plan is presented for review before execution, and no filesystem write occurs until the operator confirms. This preview stage is the default posture of the utility: it is designed to describe its intent first and act second.

When an operation proceeds, Serum Desktop copies or relocates the affected data without modifying the live Serum installation. Archives are written to a destination the operator selects, and cache refreshes rebuild index entries from the files already present on disk. Every step records the paths it used and the result it produced, and the utility prints a summary log at the end of each run. That log can be retained for audit purposes or compared against later runs to confirm that paths have not drifted.

The utility keeps no account, transmits nothing off the machine, and requires no background service. All state lives in the working directory of the release, so removing that directory removes the utility completely. Configuration is stored as plain local files, which may be edited directly or supplied per run when a different profile is needed.

## Compatibility

Serum Desktop targets the two desktop platforms where Serum projects are most often authored and shared.

- **Windows 10 and Windows 11 (64-bit)** — fully supported for the packaged desktop build. Path discovery covers the standard Serum user data locations, including per-user and shared project directories, preset caches, and sample pools.
- **macOS 12 Monterey or newer (Intel and Apple silicon)** — supported through the native macOS build. The utility resolves the Serum application support directories, user preset folders, and export targets using the platform's standard path conventions.
- **Python 3.11 or newer** — required only when running the CLI edition from source. The CLI performs the same path resolution and cache inspection as the desktop build, using local files exclusively.

Path handling is platform-aware: Windows builds normalize drive letters and user-profile variables, while macOS builds respect the tilde-based home directory and sandboxed container paths. Both editions report the exact locations they resolve before any operation is applied, so results can be verified against the host system.

Cache and folder operations are scoped to the current user's Serum data. The utility does not modify the Serum installation itself, and no network access is required for any compatibility-related operation. When a path cannot be resolved — for example, a non-standard install location — the utility reports the miss and continues with the remaining targets rather than aborting.

The desktop build is self-contained and does not depend on a separate runtime. The CLI edition is the only component with an external version requirement, and it is validated at startup against the minimum Python version listed above.

## FAQ

**What does Serum Desktop actually do?**
Serum Desktop resolves and manages the local paths that Serum uses on Windows and macOS: project directories, preset caches, sample caches, and export folders. It locates these locations, reports them, and can archive project folders to a separate destination.

**Does it modify my Serum installation or projects?**
No. Serum Desktop operates read-only against the live install by default. Writes only occur when an explicit archive or output operation is requested, and the optional preview mode prints the full plan before any file is written.

**Which platforms are supported?**
The desktop build targets Windows 10 and 11. A macOS helper is provided for path resolution and cache handling. The CLI edition runs on Python 3.11 or newer on either platform.

**Do I need an account or network connection?**
No. Serum Desktop runs entirely on the local machine. No account is required, and no project data, paths, or cache contents are uploaded anywhere.

**How are preset and sample caches handled?**
The utility enumerates cache locations for presets and samples, reports their sizes and paths, and can archive them alongside project folders. Cache contents are never altered in place.

**Can I preview operations before they run?**
Yes. Preview mode prints the resolved paths and the planned operations without writing anything. This is the recommended way to verify path resolution on a new machine.

**Where do archived exports go?**
Archive and export destinations are set explicitly per operation. If no output folder is specified, Serum Desktop reports the default target path rather than guessing.

**What does the CLI edition provide over the desktop build?**
The CLI exposes the same path resolution, cache enumeration, and archive logic with scriptable flags, making it suitable for automation and repeatable local workflows. It shares the same local-only, no-account model as the desktop build.

**Is Serum Desktop an official Serum product?**
No. Serum Desktop is an independent local utility for managing Serum-related paths and caches. It is not affiliated with or endorsed by the Serum vendor.

**How is the project licensed?**
Serum Desktop is distributed under the MIT License. See the License section for full terms.

## Disclaimer

Serum Desktop Utility is provided as a local path-management helper for Serum project directories, preset and sample caches, and export folders. It performs file-system inspection and folder operations only within the paths you explicitly select, and it does not modify Serum binaries, licenses, or audio content. All operations are executed on the local machine; no account, telemetry, or remote upload is involved.

The utility reports the resolved paths it uses and supports a preview mode that prints the planned operations before any write occurs. Users are responsible for verifying that selected directories belong to their own installation and for maintaining independent backups of project data and presets prior to running archive or relocation operations.

Serum Desktop Utility is an independent helper and is not affiliated with, endorsed by, or sponsored by the developers of Serum. Product names are referenced solely to describe compatibility and the local folder structures the utility operates on.

The software is supplied on an as-is basis, without warranties of any kind, express or implied, including fitness for a particular purpose or non-infringement. In no event shall the authors or copyright holders be liable for any claim, damages, or other liability arising from, out of, or in connection with the software or its use.

## License

Serum Desktop Utility is distributed under the MIT License, a permissive licensing model that supports both personal and commercial use of the software. The license grants any individual or organization the right to obtain, run, copy, modify, merge, publish, distribute, sublicense, and sell copies of the utility and its accompanying documentation, provided the original copyright notice and permission notice are retained in all copies or substantial portions of the software.

The utility is provided on an "as is" basis, without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose, and noninfringement. In no event shall the authors or copyright holders be liable for any claim, damages, or other liability, whether in an action of contract, tort, or otherwise, arising from, out of, or in connection with the software or its use.

Redistribution in source or binary form is permitted as long as the copyright notice, the list of conditions, and the disclaimer are preserved. Modified versions may be released under different terms, but the original attribution must remain intact. Users are encouraged to review the full license text before integrating Serum Desktop Utility into larger workflows or distributing it alongside other tooling.

Copyright (c) Serum Desktop Utility contributors.