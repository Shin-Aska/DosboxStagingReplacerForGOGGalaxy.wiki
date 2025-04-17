# Dosbox Staging Replacer for GOG Galaxy

A utility that replaces GOG Galaxy’s bundled DOSBox with [DOSBox Staging](https://dosbox-staging.github.io/), providing enhanced visual, input, and performance improvements for classic DOS games.

This tool automates:
- Scanning installed GOG Galaxy DOSBox games
- Backing up game configuration files and database entries
- Modifying launch parameters to use DOSBox Staging
- Adjusting `.conf` files for compatibility

---

## Documentation

- **[How it works](./How-It-Works)**  
  High-level architecture overview, class diagrams, and flow breakdown

- **[How to contribute](./Contributing-to-Development)**  
  Branch policy and coding standards

- **[How to Use](./How-To-Use)**  
  File backup strategy and how to roll back changes

---

## Features

- 🧠 Automatically detects DOSBox-based games in GOG Galaxy
- 💾 Creates `.bak` backups of your config files and launch tasks
- 🚀 Updates GOG database to point to DOSBox Staging
- 🛠 Supports customizable overrides via configuration editing
- 🧩 Modular C++ architecture with clear service separation

---

## Status

- Stable for internal use
- Tested against GOG Galaxy on Windows
- Linux/macOS supported for utility building and cross-path analysis

---

## Related Links

- [DOSBox Staging](https://dosbox-staging.github.io/)
- [sqlite3 C/C++ API](https://www.sqlite.org/c3ref/funclist.html)
- [argparse for C++](https://github.com/p-ranav/argparse)

---
