# ‣BOARD - Getting Started Guide

## Overview

BOARD is a dedicated application for creating contact sheets (boards) directly integrated with Capture One. It allows you to set up sheet dimensions and populate them instantly from the Capture One browser, optimizing workflow while keeping a real-time eye on the entire shoot.

## System Requirements

### Minimum Requirements
- **macOS** 10.15 (Catalina) or later
- **Intel Core i7** processor
- **16GB RAM**
- **1GB** available disk space

### Recommended Setup
- **macOS** 14.0 (Sonoma) or later
- **Apple Silicon** (M1 or later)
- **32GB RAM**
- **SSD storage** with 1GB available space

### Software Dependencies
- **Capture One** (latest version)
- **Adobe Photoshop** or **InDesign** (optional)
- **Xcode Command Line Tools**

## Installation Process

### Pre-Installation Checklist
- Ensure **Xcode Command Line Tools** are installed
- Verify **Capture One** is up to date
- Check compatibility with **Adobe Creative Cloud** apps

### Automatic Installation
1. Download `"Board installer.dmg"` from [GitHub Releases](https://github.com/Igrekess/BOARD/releases/tag/0.9.95)
2. Run the installer
3. Follow on-screen instructions
4. Configure application shortcuts

### Manual Installation
1. **Install Xcode Command Line Tools:**

   ```bash
   xcode-select --install

2. Copy BOARD.app to Capture One scripts folder:
   ```bash
   cp BOARD.app ~/Library/Scripts/Capture\ One\ Scripts/

3. Set proper permissions:
    ```bash
    chmod -R 755 ~/Library/Scripts/Capture\ One\ Scripts/BOARD.app