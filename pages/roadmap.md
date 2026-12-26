---
layout: default
title: "Roadmap"
permalink: /roadmap/
---

# Roadmap

## Released

- **pget** - Package manager (Python Gets)
- **blue** - Simple Python linter with YAML configuration
- **see** - File viewer with slicing & highlighting
- **purl** - Pure Python URL transfer tool
- **yday** - Current day of year (1-366)
- **doc** - Documentation viewer
- **sock** - Socket communication tool (send/receive messages and files)
- **path** - File and directory finder powered by pathlib
- **pyle** - Interactive disk usage explorer with curses TUI
- **pyng** - Pure Python network ping with colorized output
- **clock** - Terminal clock, stopwatch, and timer
- **redo** - Repeat a command N times with timing summary
- **matrix** - Matrix digital rain effect
- **angman** - Terminal Pac-Man with authentic arcade mechanics
- **ttm2k** - Encrypted terminal messenger in the style of the year 2000

## Newest

Twelve small tools, each grown out of one that already existed.

| Tool | What it does | Grown from |
|------|--------------|------------|
| **epoch** | Convert between Unix timestamps and dates | yday, clock |
| **octet** | Hex dump of any file or stream | see |
| **hunk** | Colored unified diff of two files | see |
| **glyph** | Inspect Unicode characters: code point, bytes, name | see, matrix |
| **radix** | Convert integers between bases 2 to 36 | matrix |
| **entropy** | Shannon entropy of files, streams, and strings | matrix, ttm2k |
| **nonce** | Secure random tokens, UUIDs, and passwords | ttm2k |
| **digest** | Compute and verify file checksums | purl |
| **resolve** | Hostnames to addresses and back | pyng, purl |
| **probe** | Check whether TCP ports are open | pyng, sock |
| **cidr** | Subnet calculator for IPv4 and IPv6 | pyng, sock |
| **sigma** | Summary statistics for a stream of numbers | redo |

## Philosophy

Each pynosaur tool follows these principles:

1. **Pure Python** - Standard library only, keeping Python's purity alive
2. **Educational** - Learn by recreating classic Unix tools
3. **Exploratory** - Breathe fresh software into old concepts
4. **Cross-platform** - Works on macOS, Linux, and Windows
5. **Extendable** - Designed to be understood and modified
