# bash-toolkit

Small Bash scripts I write while learning Bash, starting with a quick
system info check. Written and tested on Fedora KDE.

## Structure

| Directory | What's in it |
| :--- | :--- |
| [`system/`](./system/) | Scripts that show information about the system |

## Scripts

### system/

- **system-info.sh**: shows the hostname, uptime, kernel version, disk
  usage and free memory.

## Conventions

- Every script starts with a header comment: file name, description,
  usage, requirements and example output
- Comments explain why, not just what
- Scripts are checked with ShellCheck

## Requirements

- Linux with Bash
- `awk`, `df` and `free`, which come with most distros
- ShellCheck (optional, for checking scripts)

## Usage

Make a script executable and run it:

```bash
chmod +x system/system-info.sh
./system/system-info.sh
```

Shortcuts for these scripts live in the `aliases/` folder of my
[dotfiles](https://github.com/fionnlinux/dotfiles).

## Mirror

This repository is mirrored to
[Codeberg](https://codeberg.org/fionnlinux/bash-toolkit).