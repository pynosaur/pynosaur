# Pynosaur Tools

A complete catalog of the Pynosaur ecosystem. Each tool is built in pure Python using only the standard library.

[Back to Main](../)

---

### [angman](/angman/) — Terminal Pac-Man
Arcade-accurate Pac-Man in the terminal with curses. Ghost AI, fruits, power pellets, and authentic mechanics.
- **Equivalent:** PAC-MAN
- **Install:** `pget install angman`

---

### [blue](/blue/) — Python Linter
Simple Python linter with YAML configuration. Checks style, version consistency, and more.
- **Equivalent:** `flake8` / `pylint`
- **Install:** `pget install blue`

---

### [cidr](/cidr/) — Subnet Calculator
Network, netmask, broadcast, usable host range, and host count for any IPv4 or IPv6 block. Also answers whether an address is inside a block.
- **Equivalent:** `ipcalc`
- **Install:** `pget install cidr`

---

### [clock](/clock/) — Terminal Clock
Terminal clock, stopwatch, and timer with a curses TUI.
- **Equivalent:** `tty-clock`
- **Install:** `pget install clock`

---

### [digest](/digest/) — File Checksums
Compute and verify file checksums. SHA-256 by default, with MD5, SHA-1, SHA-2, SHA-3, and BLAKE2 one flag away.
- **Equivalent:** `shasum` / `md5sum`
- **Install:** `pget install digest`

---

### [doc](/doc/) — Documentation Viewer
Browse and read documentation for Pynosaur tools from the terminal.
- **Equivalent:** `man`
- **Install:** `pget install doc`

---

### [entropy](/entropy/) — Shannon Entropy Meter
Measure the Shannon entropy of files, streams, and strings in bits per byte. Tells text from binaries from compressed or encrypted data.
- **Equivalent:** `ent`
- **Install:** `pget install entropy`

---

### [epoch](/epoch/) — Unix Time Converter
Convert Unix timestamps to dates and ISO 8601 dates back to timestamps. With no argument it prints the current Unix time.
- **Equivalent:** `date +%s`
- **Install:** `pget install epoch`

---

### [glyph](/glyph/) — Unicode Inspector
Inspect every character of a text: code point, UTF-8 bytes, category, and official Unicode name. Finds invisible spaces and look-alike letters.
- **Equivalent:** `uniname`
- **Install:** `pget install glyph`

---

### [hunk](/hunk/) — File Diff
Show the differences between two files as colored unified hunks. Output is a standard unified diff that works with `patch`.
- **Equivalent:** `diff -u`
- **Install:** `pget install hunk`

---

### [matrix](/matrix/) — Matrix Digital Rain
Matrix digital rain effect for your terminal. Customizable speed, density, and colors.
- **Equivalent:** `cmatrix`
- **Install:** `pget install matrix`

---

### [nonce](/nonce/) — Random Token Generator
Generate cryptographically secure random tokens, UUIDs, and passwords from the operating system generator.
- **Equivalent:** `openssl rand` / `uuidgen`
- **Install:** `pget install nonce`

---

### [octet](/octet/) — Hex Dump
Hex dump of any file or stream: offset, bytes in hexadecimal, and printable ASCII, with skip and length controls.
- **Equivalent:** `hexdump -C` / `xxd`
- **Install:** `pget install octet`

---

### [path](/path/) — File & Directory Finder
Find files and directories with glob patterns, depth control (layers), size filtering, and tree view. Powered by `pathlib`.
- **Equivalent:** `find`
- **Install:** `pget install path`

---

### [pget](/pget/) — Package Manager
Install, update, and manage Pynosaur tools from the command line. The backbone of the ecosystem.
- **Equivalent:** `apt` / `brew`
- **Install:** `git clone https://github.com/pynosaur/pget.git && cd pget && python3 app/main.py install pget`

---

### [probe](/probe/) — TCP Port Probe
Check whether TCP ports are open, closed, or filtered with one ordinary handshake per port. No root required.
- **Equivalent:** `nc -z`
- **Install:** `pget install probe`

---

### [purl](/purl/) — URL Transfer Tool
Make HTTP requests, download files, and inspect headers -- all from pure Python.
- **Equivalent:** `curl`
- **Install:** `pget install purl`

---

### [pyle](/pyle/) — Disk Usage Explorer
Interactive disk usage explorer with a curses TUI. Browse directories sorted by size with color-coded bars and vim-style navigation.
- **Equivalent:** `ncdu` / `du`
- **Install:** `pget install pyle`

---

### [pyng](/pyng/) — Network Ping
Pure Python network ping with colorized output. No root required.
- **Equivalent:** `ping`
- **Install:** `pget install pyng`

---

### [radix](/radix/) — Base Converter
Convert integers between number bases 2 to 36. Shows binary, octal, decimal, and hexadecimal side by side.
- **Equivalent:** `bc` (ibase/obase)
- **Install:** `pget install radix`

---

### [redo](/redo/) — Command Repeater
Repeat a command N times with timing summary and statistics.
- **Equivalent:** `watch` / `repeat`
- **Install:** `pget install redo`

---

### [resolve](/resolve/) — Hostname Resolver
Resolve hostnames to addresses and addresses back to hostnames through the system resolver.
- **Equivalent:** `host` / `getent hosts`
- **Install:** `pget install resolve`

---

### [see](/see/) — File Viewer
View files with line numbers, slicing, and syntax highlighting. A modern take on `cat`.
- **Equivalent:** `cat`
- **Install:** `pget install see`

---

### [sigma](/sigma/) — Summary Statistics
Count, sum, min, max, mean, median, standard deviation, and percentiles for a stream of numbers.
- **Equivalent:** `datamash`
- **Install:** `pget install sigma`

---

### [sock](/sock/) — Socket Communication
Send and receive messages and files over TCP sockets. Supports interactive chat, one-shot messages, and file transfer.
- **Equivalent:** `netcat` / `telnet`
- **Install:** `pget install sock`

---

### [ttm2k](/ttm2k/) — Encrypted Terminal Messenger
Talk To Me 2000. An instant messenger for the terminal in the style of the year 2000, with buddy lists, nudges, and messages encrypted between the two people talking.
- **Equivalent:** MSN Messenger
- **Install:** `pget install ttm2k`

---

### [yday](/yday/) — Day of Year
Display the current day of the year (1-366). Simple, fast, useful.
- **Equivalent:** `date +%j`
- **Install:** `pget install yday`
