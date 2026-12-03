# ClickerGameProject — Incremental Game

**ClickerGameProject** is a desktop incremental game developed in Python using the PyQt5 framework.

The project combines a graphical user interface with clicker mechanics, resource accumulation and a virtual economy. Players can earn virtual currency through interactions and passive income systems, while managing their in-game progression.

## Overview

The application is built around an incremental gameplay concept.

Players accumulate virtual currency by interacting with the interface and developing their in-game businesses. The game also includes a time-based progression mechanism that calculates accumulated income based on previously recorded progress.

The project explores the development of interactive desktop applications and the integration of application logic with a graphical user interface.

## Features

- **Interactive Clicker Mechanics** — earn virtual currency through user interactions.
- **Virtual Economy** — manage accumulated currency and income.
- **Business System** — develop virtual businesses that generate income.
- **Passive Income** — accumulate resources over time.
- **Offline Progression** — calculate income generated while the application is closed.
- **Shop Interface** — a separate interface component for in-game purchases.
- **Custom GUI** — desktop interface built with PyQt5.
- **Custom Visual Assets** — graphical elements and textures created for the game.
- **JSON Data Storage** — store and retrieve game progression and configuration data.

## Technologies

- **Python** — primary programming language.
- **PyQt5** — desktop graphical user interface.
- **JSON** — data serialization and persistence.
- **Qt Widgets** — interactive interface components.
- **Object-Oriented and Modular Programming** — separation of application functionality into multiple Python modules.

## Project Structure

```text
ClickerGameProject/
├── main.py          # Main application entry point
├── main2.py         # Additional development version
├── busnes.py        # Business-related functionality
├── shop.py          # Shop interface
├── money.py         # Money-related functionality
├── monkey.py        # Additional game functionality
├── funkcias.py      # Supporting functions
├── textures.py      # Visual resources
├── setings.py       # Application settings
├── data.json        # Game progression data
├── buttons.json     # Button-related data
└── *.png / *.jpg    # Graphical assets
```

## Technical Implementation

### Graphical User Interface

The application uses PyQt5 to create a desktop interface with interactive buttons, labels and separate application windows.

The interface uses custom styling to provide a consistent visual appearance.

### Incremental Economy

The game implements a virtual currency system with different income sources.

Business-related progression is based on configurable income values, allowing the game to calculate accumulated resources over time.

### Time-Based Progression

The application uses timestamps to calculate income generated between application sessions.

When the game is launched, it compares the current time with the previously saved timestamp and calculates additional currency based on the configured passive income rates.

### Data Persistence

JSON files are used to store and retrieve application data.

This approach allows game progression and relevant configuration values to persist between sessions without requiring an external database.

## Learning Objectives

This project provided practical experience with:

- Python desktop application development.
- Designing graphical interfaces with PyQt5.
- Connecting GUI elements with application logic.
- Implementing incremental game mechanics.
- Working with time-based calculations.
- Reading and writing JSON data.
- Organizing application functionality across multiple modules.
- Managing graphical resources and interface styling.

## Disclaimer

ClickerGameProject is a personal educational project developed to explore Python, GUI programming and application logic.

Some components represent ongoing development and experimentation rather than a fully polished commercial application.

---

**Author:** [kurunukoleh](https://github.com/kurunukoleh)

**Repository:** [ClickerGameProject](https://github.com/kurunukoleh/ClickerGameProject)
