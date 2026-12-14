# PlyFS

> **Cross-platform multi-FS VFS, Windows FUSE (`WinFsp` / `Dokany` / `ProjFS`) & Linux `FUSE3` — mount archives, disk images, and 28+ filesystems without extracting, plus CowGit CoW workspaces & indexed `.plyenv` dependency snapshots.**
>
> 跨平台多文件系统 VFS、Windows FUSE（`WinFsp` / `Dokany` / `ProjFS`）与 Linux `FUSE3` —— 压缩包、磁盘镜像与 28+ 文件系统免解压挂载，以及 CowGit 写时复制工作区与索引化 `.plyenv` 依赖快照（MIT 核心与可选 GPL/LGPL 插件物理隔离）。

[Website (`plyfs.github.io`)](https://plyfs.github.io) | [CowGit & AI Agents](https://plyfs.github.io/agents/) | [FUSE SDK](https://plyfs.github.io/windows-fuse/) | [Archive & Disk](https://plyfs.github.io/archive-mount/) | [Gaming](https://plyfs.github.io/gaming/) | [Android ROM](https://plyfs.github.io/android/) | [SSHFS](https://plyfs.github.io/sshfs/) | [Releases](https://github.com/plyfs/plyfs/releases)

## Highlights (`v0.4.0`)

- **Zero-Extract Multi-FS VFS (28+ Formats)**: Mount `ZIP` / `TAR` / `SquashFS` / `DwarFS` / `ISO` / `UDF` / `WIM` / `EROFS` / `F2FS` / `Ext2/4` / `APFS` / `Btrfs` / `XFS` / `FAT32` / `exFAT` / `NTFS` / `QCOW2` / `VHDX` / `DMG` / `Seekable Zstd` / `HTTP(S) Range` / `SFTP` with chained container probing and COW overlays.
- **CowGit & Indexed `.plyenv` Dependency Snapshots**: Instant Copy-on-Write Git sandboxes and worktrees across Windows (`WinFsp` / `Dokany 2`), Linux (`FUSE3`), and macOS (`APFS clonefile`), with Windows **FSMonitor v2** integration, `cowgit env` deduplicated DwarFS snapshots (`seal` / `snapshots` / `prune` / O(1) `reset`), concurrent multi-agent registry locking, and a **14-tool MCP server** for AI coding agents.
- **Drop-in FUSE3 / FUSE2 & Python SDK**: Pure-MIT `<fuse3/fuse.h>`, `<fuse.h>`, `<fuse3/fuse_lowlevel.h>`, L2 userspace `/dev/fuse` 7.31 wire-protocol engine (`fusewire://`), `plyfs-sdk` C11 ABI (`pkg-config` / `find_package`), and zero-compiler Python bindings (`plyfs.open`, `mount`, `SimpleFS`, `fusepy`).

## Quick Install

- **Windows 10/11 (Full Desktop — WinFsp 2.2 + optional GPL plugins + Explorer menu & Settings UI)**:
  ```powershell
  irm https://plyfs.github.io/install-full.ps1 | iex
  ```
- **Windows 10/11 (Pure-MIT CLI, no UAC)**:
  ```powershell
  irm https://plyfs.github.io/install.ps1 | iex
  ```
- **Linux (`glibc >= 2.28` / static `musl`, `x86_64` & `arm64`) & macOS `13.0+` Universal**:
  ```sh
  curl -fsSL https://plyfs.github.io/install.sh | sh
  ```
- **Package Managers**:
  - Homebrew (macOS / Linuxbrew): `brew install plyfs/tap/plyfs` (or `brew install plyfs/tap/cowgit`)
  - Scoop (Windows MIT): `scoop bucket add plyfs https://github.com/plyfs/scoop-bucket && scoop install plyfs`

## Repositories & License Boundaries

| Repository | License Scope | Purpose |
|---|---|---|
| [`plyfs/plyfs`](https://github.com/plyfs/plyfs) | **MIT** | Core VFS abstraction (`plyfs::plyfs`), `plyfs-sdk` C11 / Drop-in FUSE3 ABI, Python SDK, `plyfs` & `cowgit` CLIs, `cowgit env`, 14-tool MCP server, Windows ProjFS / Linux FUSE3 & release assembly |
| [`plyfs/plyfs-backends`](https://github.com/plyfs/plyfs-backends) | **MIT / Permissive** | 25+ pure-MIT filesystem, container & remote block engines (`APFS`, `EROFS`, `F2FS`, `Ext2`, `Btrfs`, `XFS`, `WIM`, `DMG`, `QCOW2`, `VHDX`, `SquashFS`, `Seekable Zstd`, `ZipFs`, `HTTP Range`, `SFTP`, …) |
| [`plyfs/plyfs-plugins-gpl`](https://github.com/plyfs/plyfs-plugins-gpl) | **GPLv2+ / GPLv3 / LGPLv3** | Physically isolated optional Windows plugins (`WinFsp`, `Dokany 2`, `DwarFS`, `ntfs-3g`, `fuse2fs`) |
| [`plyfs/plyfs.github.io`](https://github.com/plyfs/plyfs.github.io) | **MIT** | Official website, scenario guides & one-line installer CDN (`install.ps1` / `install-full.ps1` / `install.sh`) |
| [`plyfs/homebrew-tap`](https://github.com/plyfs/homebrew-tap) | **MIT** | Official Homebrew tap for `plyfs` and `cowgit` (macOS Universal & Linuxbrew) |
| [`plyfs/scoop-bucket`](https://github.com/plyfs/scoop-bucket) | **MIT** | Official Scoop bucket for `plyfs` (pure-MIT Windows x64 CLI) |
