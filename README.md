# bash-toolkit

A collection of Bash scripts for Linux system administration and automation. Written to be readable, well-commented, and aligned with real sysadmin workflows — built and tested on Fedora and AlmaLinux.

## Structure

| Directory | Purpose | Status |
| :--- | :--- | :--- |
| [`system/`](./system/) | System information and status reporting | Active |
| `network/` | Network diagnostics and utilities | Planned |
| `monitoring/` | Log parsing, uptime, and alerting | Planned |
| `utils/` | General purpose tools | Planned |

Scripts from the later parts of my planned Learning Bash series on [fionnlinux.com](https://fionnlinux.com) will land here as the series progresses.

## Current Scripts

### system/
- **system-info.sh** — displays hostname, uptime, kernel version, disk usage, and free memory.

## Conventions

- Every script starts with a header comment: filename, description, usage, requirements, and example output
- Comments explain why, not just what
- Scripts are checked with ShellCheck

## Requirements

- Fedora or any RHEL-compatible distribution (AlmaLinux, RHEL)
- Bash
- Standard GNU coreutils (`awk`, `df`, `free`)
- ShellCheck (optional, for checking scripts)

## Usage

Make a script executable and run it:

```bash
chmod +x system/system-info.sh
./system/system-info.sh
```

Shortcuts for these scripts live in the `aliases/` directory of my [dotfiles](https://github.com/fionnlinux/dotfiles).

## Mirror

This repository is mirrored to [Codeberg](https://codeberg.org/fionnlinux/bash-toolkit).

## Author

[fionnlinux](https://github.com/fionnlinux) — learning Bash and Linux in public. Corrections welcome.