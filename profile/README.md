# PlyFS (`ply-labs`)

> **Cross-platform multi-FS VFS, Pure-MIT C11 Plugin DSOs, Windows FUSE (`WinFsp` / `Dokany` / `ProjFS`) & Linux `FUSE3` — mount archives, disk images, and 28+ filesystems without extracting, plus self-healing `PLYSLAB3` CowGit CoW sandboxes.**
>
> 跨平台多文件系统 VFS、纯 MIT C11 动态插件数据面、Windows FUSE（`WinFsp` / `Dokany` / `ProjFS`）与 Linux `FUSE3` —— 压缩包、磁盘镜像与 28+ 文件系统免解压挂载，以及自愈 `PLYSLAB3` CowGit 写时复制沙盒（MIT 核心与可选 GPL/LGPL 插件物理隔离）。

[Website (`ply-labs.github.io`)](https://ply-labs.github.io) | [CowGit & AI Agents](https://ply-labs.github.io/agents/) | [FUSE SDK](https://ply-labs.github.io/windows-fuse/) | [Archive & Disk](https://ply-labs.github.io/archive-mount/) | [Gaming](https://ply-labs.github.io/gaming/) | [Android ROM](https://ply-labs.github.io/android/) | [SSHFS](https://ply-labs.github.io/sshfs/) | [Releases (`v0.7.2`)](https://github.com/ply-labs/plyfs/releases/tag/v0.7.2)

## Highlights (`v0.7.2`)

- **Pure-MIT C11 Dynamic-Linking Plugin DSOs**: Three standalone C11 data-plane shared libraries shipped with SHA-256 `plugins.d/*.toml` manifests across Linux (`glibc` x86_64/arm64), macOS Universal (`arm64`+`x86_64`), and Windows (`x64`):
  - `libplyfs` (`plyfs_vfs_v1`): core VFS bridge & layout-verified C11 ABI (`plyfs_query_abi_layout`)
  - `libplyfs_vstream` (`plyfs_vstream_v1`): VirtualStream / VirtualZip zero-copy streaming engine with LZ4 Frame L1 & bounded cross-file LRU cache
  - `libplyfs_cas` (`plyfs_cas_v1`): unified Slab/Merkle + CAS `io_uring` + `PLYIDX02` index data plane
- **Zero-Extract Multi-FS VFS (28+ Formats) & Linux FUSE3 Tier 1+3**: Mount `ZIP` / `TAR` / `SquashFS` / `DwarFS` / `ISO` / `UDF` / `WIM` / `EROFS` / `F2FS` / `Ext2/4` / `APFS` / `Btrfs` / `XFS` / `FAT32` / `exFAT` / `NTFS` / `QCOW2` / `VHDX` / `DMG` / `Seekable Zstd` / `HTTP(S) Range` / `SFTP` with Linux FUSE3 Tier 1 Low-Level default engine, Tier 3 SHM-L1/L2 shared-memory acceleration, and VFS-native `TrustBoundaryGuard` write-boundary protection.
- **CowGit, Self-Healing `PLYSLAB3` ECC & 30-Tool MCP**: Instant Copy-on-Write Git sandboxes and worktrees across Windows (`WinFsp` / `Dokany 2` / `ProjFS`), Linux (`FUSE3`), and macOS (`APFS clonefile`), backed by single-file `PLYSLAB3` (`RS(255,223)` + RAID-6 `P+Q` ECC), `cowgit env` snapshots, zero-UAC Ed25519 auto-updates (`plyfs-svc`), and a **30-tool MCP server** for AI coding agents.
- **Drop-in FUSE3 / FUSE2 & Python SDK**: Pure-MIT `<fuse3/fuse.h>`, `<fuse.h>`, `<fuse3/fuse_lowlevel.h>`, L2 userspace `/dev/fuse` wire-protocol engine (`fusewire://`), `plyfs-sdk` C11 ABI (`pkg-config` / `find_package`), and zero-compiler Python bindings (`plyfs.open`, `mount`, `SimpleFS`, `fusepy`).

## Quick Install

- **Windows 10/11 (Full Desktop — WinFsp 2.2 + optional GPL plugins + Explorer menu & Settings UI)**:
  ```powershell
  irm https://ply-labs.github.io/install-full.ps1 | iex
  ```
- **Windows 10/11 (Pure-MIT CLI, no UAC)**:
  ```powershell
  irm https://ply-labs.github.io/install.ps1 | iex
  ```
- **Linux (`glibc >= 2.28` / static `musl`, `x86_64` & `arm64`) & macOS `13.0+` Universal**:
  ```sh
  curl -fsSL https://ply-labs.github.io/install.sh | sh
  ```
- **Package Managers**:
  - Homebrew (macOS / Linuxbrew): `brew install ply-labs/tap/plyfs` (or `brew install ply-labs/tap/cowgit`)
  - Scoop (Windows MIT): `scoop bucket add plyfs https://github.com/ply-labs/scoop-bucket && scoop install plyfs`

## Public Repositories & License Boundaries

| Repository | License Scope | Purpose |
|---|---|---|
| [`ply-labs/plyfs`](https://github.com/ply-labs/plyfs) | **MIT** | Core VFS abstraction (`libplyfs`), `libplyfs_vstream`, `libplyfs_cas`, `plyfs-sdk` C11 / Drop-in FUSE3 ABI, Python SDK, `plyfs` & `cowgit` CLIs, 30-tool MCP server, TrustBoundaryGuard, Windows ProjFS / Linux FUSE3 & release assembly |
| [`ply-labs/plyfs-backends`](https://github.com/ply-labs/plyfs-backends) | **MIT / Permissive** | 25+ pure-MIT filesystem, container & remote block engines (`APFS`, `EROFS`, `F2FS`, `Ext2`, `Btrfs`, `XFS`, `WIM`, `DMG`, `QCOW2`, `VHDX`, `SquashFS`, `Seekable Zstd`, `ZipFs`, `HTTP Range`, `SFTP`, …) |
| [`ply-labs/plyfs-plugins-gpl`](https://github.com/ply-labs/plyfs-plugins-gpl) | **GPLv2+ / GPLv3 / LGPLv3** | Physically isolated optional Windows Full-GPL bundle & plugins (`WinFsp`, `Dokany 2`, `DwarFS`, `ntfs-3g`, `fuse2fs`) + GPL CCS archives |
| [`ply-labs/ply-labs.github.io`](https://github.com/ply-labs/ply-labs.github.io) | **MIT** | Official website, scenario guides, Ed25519 update manifests & one-line installer CDN (`install.ps1` / `install-full.ps1` / `install.sh`) |
| [`ply-labs/homebrew-tap`](https://github.com/ply-labs/homebrew-tap) | **MIT** | Official Homebrew tap for `plyfs` and `cowgit` (macOS Universal & Linuxbrew) |
| [`ply-labs/scoop-bucket`](https://github.com/ply-labs/scoop-bucket) | **MIT** | Official Scoop bucket for `plyfs` (pure-MIT Windows x64 CLI) |
