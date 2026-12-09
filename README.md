# Avernum3Character-Editor

<div align="center">
 <a href="https://github.com/WidowChamber/GFDG/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-e11d48?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-key-capabilities"><img src="https://img.shields.io/badge/HOTKEYS-SHORTCUTS-0369a1?style=for-the-badge&logo=visualstudiocode&logoColor=white&labelColor=161b22" alt="HOTKEYS"></a> <a href="#-frequently-asked-questions"><img src="https://img.shields.io/badge/FAQ-ANSWERS-db2777?style=for-the-badge&logo=book&logoColor=white&labelColor=161b22" alt="FAQ"></a>
 <br>
 <a href="#-key-capabilities"><img src="https://img.shields.io/badge/FEATURES-MODULES-1d4ed8?style=for-the-badge&logo=sparkles&logoColor=white&labelColor=161b22" alt="FEATURES"></a> <a href="#-workflows--usage"><img src="https://img.shields.io/badge/ARCHIVE-READY-0d9488?style=for-the-badge&logo=docker&logoColor=white&labelColor=161b22" alt="ARCHIVE"></a>
</div>

Avernum 3 Character Editor is a comprehensive, user‑friendly tool designed to simplify the creation, modification, and management of character data for the Avernum 3 series. Whether you are a veteran modder, a newcomer to the Avernum community, or simply a fan wishing to experiment with new character builds, this editor gives you full control over every aspect of a character’s appearance, statistics, equipment, and narrative attributes. The application is built with cross‑platform compatibility in mind, supporting Windows, macOS, and Linux distributions out of the box.

---

## Overview

Avernum 3 introduces a rich character system that balances traditional RPG mechanics with a dynamic, story‑driven experience. The official game files contain a complex XML/JSON data structure that governs every character’s traits, from base stats and skill points to visual models and dialogue lines. Modifying these files manually is error‑prone and time‑consuming, especially for large projects involving dozens of characters.

The Avernum3Character-Editor streamlines this process by providing:

- A **graphical interface** that visually maps the underlying data structure, allowing instant feedback.
- **Batch editing** capabilities for applying common changes across multiple characters.
- **Validation** that checks for data consistency and warns against common pitfalls before saving.
- **Export/import** functionality that lets you share your creations with the community or integrate them into your own projects.
- **Version control integration** (Git, Mercurial, etc.) to keep your character builds organized and reproducible.

Beyond the core features, the editor includes a scripting engine that lets advanced users write custom Lua scripts for automating repetitive tasks, such as recalculating derived stats after a change or generating randomized character packs.

---

## Key Features

- **Intuitive UI** – A clean, responsive layout that groups character properties into logical tabs: *Basic Info*, *Stats*, *Skills*, *Equipment*, *Appearance*, *Backstory*, and *Advanced*.
- **Live Preview** – Drag‑and‑drop a character model or sprite into the preview pane to see how changes affect the visual representation immediately.
- **Data Validation** – Built‑in checks enforce rules such as maximum skill points, valid item IDs, and proper alignment of stat modifiers. Errors are highlighted in real time.
- **Batch Operations** – Select multiple characters from the list and apply bulk changes to attributes, equipment sets, or skill distributions.
- **Scriptable Automation** – Use Lua to write custom scripts that run on load, on change, or on export, enabling complex workflows without leaving the editor.
- **Undo/Redo Stack** – Unlimited undo/redo history ensures that experimentation never becomes a risk.
- **Export Formats** – Save characters in the official Avernum 3 JSON format, a lightweight XML variant, or a custom CSV for external tools.
- **Import Compatibility** – Load existing character files from any supported version of Avernum 3 and automatically migrate legacy data.
- **Cross‑Platform** – Built with Qt5/Qt6 and C++17, the editor runs on Windows 10+, macOS 10.14+, and popular Linux distributions.
- **Extensible Plugin System** – Developers can create plugins in C++ or Python to extend the editor’s capabilities (e.g., new validation rules, UI widgets, or export formats).

---

## Configuration

The editor’s behavior can be tailored through a combination of GUI settings and external configuration files.

### GUI Settings

1. **Open the Settings dialog** from the *File* menu or the gear icon in the top right corner.
2. Adjust the following options:
 - **Theme**: Light, Dark, or System Default.
 - **Autosave Interval**: Number of seconds before an unsaved change is automatically written to disk.
 - **Default Export Path**: Folder where exported character files are stored.
 - **Batch Processing**: Enable or disable automatic batch validation.
 - **Script Execution**: Toggle whether user scripts run automatically on load or require manual invocation.

### External Configuration

A plain text file named `avernum3editor.ini` can be placed in the application’s data directory (e.g., `%APPDATA%\Avernum3Editor` on Windows). The file supports the following sections:

```ini
[General]
Language=en
LogLevel=INFO

[Validation]
MaxSkillPoints=100
AllowNegativeStats=false

[Paths]
ItemDatabase=C:\Games\Avernum3\items.json
ModelDirectory=C:\Games\Avernum3\models\
```

Each key can be overridden via the GUI, and changes to the file take effect upon the next launch.

---

## Usage Steps

Below is a step‑by‑step guide to get you started with creating a new character and exporting it for use in Avernum 3.

### 1. Launch the Application

Double‑click the executable or run `avernum3editor` from the command line. The main window opens with a file browser on the left and the editing pane on the right.

### 2. Create or Import a Character

- **New Character**: Click *File → New Character*. A dialog will prompt you for a name, race, and class. The editor will generate a skeleton file with default values.
- **Import Existing**: Click *File → Import* and select a JSON, XML, or CSV file from your project. The editor will parse the data and populate all tabs.

### 3. Edit Basic Information

Navigate to the *Basic Info* tab. Here you can set:

- **Name**: The character’s in‑game display name.
- **Gender**: Male, Female, or Other (used for selecting appropriate models).
- **Race**: Human, Elf, Dwarf, etc.
- **Class**: Warrior, Mage, Rogue, etc.
- **Alignment**: Good, Neutral, Evil.

### 4. Configure Stats

Switch to the *Stats* tab. Adjust base values for:

- **Strength, Dexterity, Constitution, Intelligence, Wisdom, Charisma**.
- **Hit Points**, **Mana**, **Stamina**.
- **Derived Stats** (Attack Power, Defense, Spell Power) are calculated automatically based on base stats and equipped items.

Use the slider or numeric input to fine‑tune each value. The editor will validate that the total points allocated do not exceed the maximum allowed.

### 5. Assign Skills

Open the *Skills* tab. Skills are organized by category (Combat, Magic, Crafting, Social). For each skill:

- Set the **Skill Level** (0–10).
- Toggle **Mastery** if the character has specialized training.
- Add optional **Skill Notes** for custom behavior.

Batch operations are available: select multiple skills and apply a uniform level increment.

### 6. Equip Items

In the *Equipment* tab, drag items from the *Item Browser* into the appropriate slots (Head, Body, Legs, Weapon, Shield, etc.). The editor will:

- Verify that the item is compatible with the character’s class and race.
- Recalculate stats affected by the equipment.
- Highlight any conflicts (e.g., equipping two one‑handed weapons).

### 7. Define Appearance

The *Appearance* tab offers controls for:

- **Model Selection**: Choose from pre‑loaded 3D models or import custom ones.
- **Color Schemes**: Adjust hair, skin, and clothing colors via a color picker.
- **Animations**: Assign default idle, walk, and combat animations.

A live preview pane updates in real time, showing the current model with all selected options.

### 8. Write Backstory

The *Backstory* tab is where you craft the narrative context:

- **Biography**: A short paragraph describing the character’s history.
- **Quirks**: Optional tags that influence dialogue generation.
- **Dialogue Lines**: Add or edit pre‑defined lines that the character may say in specific scenarios.

These entries are stored as part of the character’s JSON file and will be referenced by the game engine.

### 9. Advanced Settings

For power users, the *Advanced* tab exposes:

- **Custom Scripts**: Write Lua code that runs when the character is loaded or when a specific attribute changes.
- **Metadata**: Add tags, version numbers, or external references.
- **Export Filters**: Define which fields should be included when exporting to a specific format.

### 10. Save and Export

Once satisfied, click *File → Save* to write the character to disk. To export:

1. Choose *File → Export*.
2. Select the desired format (JSON, XML, CSV).
3. Pick an output directory (the default path from settings will be pre‑filled).
4. Click *Export*.

The editor will run a final validation pass and generate a log of any issues that need attention.

---
