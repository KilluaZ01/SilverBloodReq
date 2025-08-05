# 🧙 Silver and Blood Daily Login Bot

Silver and Blood Bot is a Windows automation tool built with Python and ADB that automates daily login and reward claiming for the mobile game **Silver and Blood** using **LDPlayer 9**. It features a GUI interface to configure accounts, guest names, and auto-claim schedules.

---

## 🚀 Features

### ✅ Core Features
- GUI-based configuration for multiple guest accounts
- Automated login and reward claiming
- Uses LDPlayer + ADB to tap buttons and control game flow
- Batch system to run multiple accounts in cycles
- Built-in screen detection using OpenCV template matching
- Auto-relaunch game if not on expected screen

### ⏰ Scheduled Login
- Optional **Auto-Claim Time** for unattended daily login
- Runs silently in background when scheduled

---

## 🛠 Installation & Setup

### 📦 Prerequisites
- **Windows 10 or higher**
- **LDPlayer 9 installed**
- Your base LDPlayer instance prepared (game installed, tutorial skipped)

### 📁 Setup Steps
1. **Download the installer** `.exe` and run it.
2. The setup will install:
   - The bot executable
   - `screenshots/` folder with templates
   - `batches.json` for tracking login progress
3. Launch **Silver and Blood Bot** from the desktop/start menu.

---

## 🧭 How to Use

### 🧾 Input Fields in the GUI

| Field             | Description |
|------------------|-------------|
| **Base Instance Name** | Name of the prepared LDPlayer instance (e.g., `Base_Instance`) that the bot will clone |
| **Cloned Instance Name** | Name of the Cloned Instance |
| **Total Accounts**     | Total number of guest accounts you want the bot to manage (e.g., `10`) |
| **Batch Size**         | Number of accounts to run in one batch cycle (e.g., `2` = 5 cycles for 10 accounts) |
| **Guest Name**         | Prefix for guest account names (e.g., `Test_` → accounts become `Test_1`, `Test_2`, etc.) |
| **Auto-Claim Time**    | (Optional) Time of day to automatically run the bot (e.g., `08:00`) |

---

### 🟢 Start Bot Button

- Begins the login and reward claim process.
- Clones the base LDPlayer instance and runs batches in cycles.
- Automatically detects screens (start, download, etc.)
- Taps appropriate buttons and claims 7-day and 14-day rewards.
- Quits instance after claiming to save resources.

---

### 🔁 Enable Daily Login Toggle

- Enables scheduled daily execution.
- The bot will run automatically at the specified **Auto-Claim Time**.
- Runs in background using Windows Task Scheduler.

---

## 📁 Project Structure

| File / Folder         | Purpose |
|------------------------|---------|
| `gui_main.exe`         | Final compiled bot executable |
| `screenshots/`         | Template images for screen detection |
| `batches.json`         | Tracks login progress for each account |
| `tap_macro.py`         | Taps screen using ADB |
| `screen_detector.py`   | OpenCV-based screen detection logic |
| `claim_login.py`       | Handles full reward claiming logic |
| `parallel_runner.py`     | Launching, quitting, and interacting with LDPlayer |

---

## 🔐 Notes & Warnings

- Make sure **LDPlayer 9** is installed and configured.
- Base instance should have **game pre-installed** and tutorial **skipped**.
- Only **one LDPlayer instance** should be running before you start.
- Bot deletes and recreates cloned instances each run. Do not rename them manually.
- All actions are based on **template matching** — templates must match your emulator resolution (typically 1600x900).

---

## 💡 Tips

- Use **short batch sizes** (2–3) for stability if system resources are limited.
- Set **Auto-Claim Time** during off-peak hours (e.g., 8:00 AM) if scheduling.
- For each new device/account wipe: let the bot start from a clean guest.

---

> “Automation is good, so long as you know exactly where to put the machine.”  
> — *Eliyahu Goldratt*
