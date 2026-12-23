# SigmaOS-pkgstats

Package statistics and reporting. Inspired by Arch Linux `pkgstats`.

## Overview

`sigmaos-pkgstats` provides package statistics and system reports. It shows package counts, sizes, repository distribution, orphaned packages, and available updates. Statistics can be exported in various formats.

## Features

- **Summary statistics**: Total packages, sizes, system info
- **Repository stats**: Package counts by repository
- **Top packages**: Largest packages by size
- **Orphan detection**: Find packages with no reverse dependencies
- **Update status**: Show available updates
- **Export options**: Export to JSON, CSV, or text format
- **Verbose output**: Detailed information

## Installation

```bash
./tools-sigmaos.sh install
```

## Usage

```bash
# Show summary statistics
sigmaos-pkgstats --summary

# Show detailed statistics
sigmaos-pkgstats --detailed

# Show packages by repository
sigmaos-pkgstats --repos

# Show top 20 largest packages
sigmaos-pkgstats --top 20

# Show orphaned packages
sigmaos-pkgstats --orphans

# Show available updates
sigmaos-pkgstats --updates

# Export to JSON
sigmaos-pkgstats --export stats.json --format json
```

## Options

| Option | Description |
|--------|-------------|
| `-s, --summary` | Show summary statistics |
| `-d, --detailed` | Show detailed statistics |
| `-r, --repos` | Show package counts by repository |
| `-t, --top` | Show top packages by size |
| `-o, --orphans` | Show orphaned packages |
| `-u, --updates` | Show available updates |
| `-e, --export` | Export statistics to file |
| `-f, --format` | Output format (text, json, csv) |
| `-v, --verbose` | Verbose output |
| `-h, --help` | Show this help |

## What's next

- Declared next milestone: Integration with sigmaos-doctor
- Regression-watch: keep parity audits green, respond to fleet issues, and document behavior changes in `wiki/`.
- Agent entry points: `AGENTS.md` (rules), `STATUS.md` (current state + fleet connections), `COMPONENT.toml` (contract), `wiki/` (full docs).

## See Also

- [SigmaOS-pacman](https://github.com/AaryanSinghChauhan09/SigmaOS-pacman) - Pacman wrapper
- [SigmaOS-debtap](https://github.com/AaryanSinghChauhan09/SigmaOS-debtap) - Dependency analysis
- [SigmaOS-checkupdates](https://github.com/AaryanSinghChauhan09/SigmaOS-checkupdates) - Check for updates
