# 🏠 Home · DosboxStagingReplacerForGOGGalaxy Wiki

Welcome to the **Dosbox Staging Replacer for GOG Galaxy** project!  
This tool automates the process of replacing GOG's default DOSBox launcher with **DOSBox Staging**, offering better compatibility, visuals, and control for classic games installed via GOG Galaxy.

---

## 📂 Project Structure

The codebase is organized into the following main components:

| Module        | Responsibility                                                          |
|---------------|---------------------------------------------------------------------------|
| `main.cpp`    | Entry point. Handles CLI parsing and orchestration.                     |
| `services/`   | Logic for editing configs, updating databases, and managing backups.     |
| `interfaces/` | SQL models, result parsing, and abstract interfaces.                     |
| `helpers/`    | Utilities for file scanning, install locating, and backup handling.      |
| `libs/`       | External/third-party dependencies (if any).                              |

---

## 📦 Core Components

### `GogGalaxyService`
Handles reading from and writing to the GOG Galaxy SQLite database.

- Disables original PlayTasks
- Inserts new DOSBox Staging launch tasks
- Retrieves game and user metadata

### `ScriptEditService`
Modifies `.conf` files for compatibility with DOSBox Staging.

- Disables `fullscreen`
- Resolves `autoexec` relative paths

### `FileBackupService`
Creates `.bak` backups of important files and supports restoration.

---

## 🧰 Helpers

- **`DirectoryScanner`** – Lists and filters files in directories
- **`InstallationFinder`** – Locates GOG Galaxy and DOSBox installations
- **`InstallationVerifier`** – Verifies installation paths are valid
- **`DataExporter`** – Exports results (e.g., JSON)

---

## 🧠 SQL Abstraction Layer

### `SqlService` (abstract base)
Defines a generic database interface, connection management, and query execution.

### `SqlLiteService`
SQLite-specific implementation using `sqlite3`, includes query binding and execution.

### `StatementParser` and `SqliteStatementParserFactory`
Map SQL statement results into typed C++ model objects.

---

## 📊 Class Diagrams


