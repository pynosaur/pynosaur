<p align="center">
  <img src="logo.png" alt="Pynosaur Logo" width="250">
</p>

<h1 align="center">Pynosaur</h1>

<p align="center">
  <strong>Reimagining CLI tools through pure Python</strong>
</p>

<p align="center">
  <code>v0.2.0</code>
</p>

<p align="center">
  Pure Python • Cross-platform • Educational
</p>

<p align="center">
  <a href="https://github.com/sponsors/Pynosaur">
    <img src="https://img.shields.io/badge/Sponsor-Support_Pynosaur-green?style=for-the-badge" alt="Sponsor Pynosaur">
  </a>
</p>

---

## Overview

Pynosaur is an ecosystem of lightweight command-line tools built for **learning, training, and exploration**. Each tool reimagines a familiar concept — from networking and file navigation to text processing and beyond — using nothing but pure Python and the standard library.

**Designed for learners and extenders** - These tools are deliberately simple and well-documented, making them perfect for:
- **Learning by reading** - Understand how CLI tools work under the hood
- **Learning by extending** - Fork, modify, and build upon existing tools
- **Pure Python exploration** - No external dependencies, just the standard library
- **Training ground** - Practice software design and Unix philosophy

## Used in Real Work

Pynosaur is educational first. It has also been used on real projects at large companies, including in the cybersecurity industry, on machines where `apt`, `pip` and PyPI were not available.

## Quick Start

Install **pget** (Python Gets), the package manager for the Pynosaur ecosystem. All it needs is Python 3:

```bash
git clone https://github.com/pynosaur/pget.git
cd pget
python3 app/main.py install pget
```

pget installs itself into `~/.pget/bin` and adds that folder to your PATH. Open a new shell, then:

```bash
# Install any Pynosaur tool
pget install see
pget install yday

# Start using them
see README.md
yday
```

Every binary pget downloads is checked against the SHA-256 that GitHub publishes for it. If it does not match, nothing is installed.

## Philosophy

Every Pynosaur tool follows these principles:

1. **Pure Python** - Standard library only, no external dependencies
2. **Educational** - Learn by building real, usable tools
3. **Exploratory** - Reimagine familiar concepts with fresh eyes
4. **Cross-platform** - Binaries for macOS and Linux; script mode anywhere Python 3 runs
5. **Self-contained** - Single binary, no runtime dependencies
6. **Verified** - Nothing is installed unless its checksum matches

## Why Pynosaur?

This project exists to:
- **Empower learners** - Readable, extendable tools you can actually understand
- **Train developers** - Learn Python and Unix concepts through real tools
- **Explore ideas** - Understand the thinking behind the tools we use every day
- **Keep Python pure** - Prove what's possible with just the standard library
- **Enable extension** - Fork any tool and make it yours

**Use them. Learn from them. Extend them.** Every tool is designed to be understood and modified. It's not about replacing what exists — it's about understanding how it works and making it yours.

## Documentation

- [Creating a Program](https://github.com/Pynosaur/pynosaur/blob/main/pages/creating-a-program.md) - Build your own Pynosaur tool
- [Roadmap](/roadmap/) - Upcoming tools and features
- [Contributing](/contributing/) - Help build the ecosystem

## License

MIT Licensed

---

<p align="center">
  Developed by <a href="https://www.linkedin.com/in/vvrmatos">Victor Matos</a> (<a href="https://github.com/vvrmatos">@SpacemanY2K38</a>)
  •
  <a href="https://github.com/pynosaur">The project on GitHub</a>
  •
  <a href="https://github.com/sponsors/vvrmatos">Sponsor the developer</a>
</p>
