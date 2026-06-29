# Basic Keylogger

## Overview

This project is a simple implementation of a keylogger developed for educational and cybersecurity awareness purposes. It demonstrates how keyboard events can be captured programmatically and stored in a log file.

The application records all keystrokes along with timestamps and saves them locally for analysis. It also supports graceful termination using the Escape key or keyboard interruption.

**Disclaimer:** This project is strictly intended for educational purposes only. Unauthorized use of keyloggers on systems without explicit permission is illegal and unethical.

## Features

* Captures and logs all keyboard inputs
* Records timestamps for each keystroke
* Identifies and labels special keys (Enter, Space, Backspace, etc.)
* Stores logs in a local text file (`keylog.txt`)
* Displays captured keystrokes in real-time on the console
* Graceful termination using the Escape key or `Ctrl + C`
* Session start and end tracking

## Cybersecurity Concepts Demonstrated

### Keystroke Logging

A keylogger is a program that records keyboard inputs. This project demonstrates how keystrokes can be monitored and captured using event listeners.

### Event Monitoring

The application uses keyboard event listeners to detect and process every key press in real time.

### Logging and Audit Trails

All captured keystrokes are stored along with timestamps, creating an audit trail that can be analyzed later.

### Security Awareness

Understanding how keyloggers work helps cybersecurity professionals recognize potential threats and develop strategies to protect systems from unauthorized monitoring.

### Ethical Hacking Principles

This project emphasizes responsible and ethical use of cybersecurity knowledge. Keylogging techniques should only be used in authorized environments for learning, testing, or security research.

## Functionality

### 1. Keystroke Capture

The program continuously listens for keyboard events and records every key pressed by the user.

### 2. Special Key Recognition

Special keys are converted into readable labels.

Examples:

```text
Space      → [SPACE]
Enter      → [ENTER]
Backspace  → [BACKSPACE]
Tab        → [TAB]
Escape     → [ESC]
```

### 3. Timestamp Logging

Each captured key is stored with the exact date and time of occurrence.

Example log entry:

```text
[2026-06-29 14:35:12] a
[2026-06-29 14:35:15] [SPACE]
[2026-06-29 14:35:18] [ENTER]
```

### 4. Session Tracking

The application automatically records the start and end time of each logging session.

Example:

```text
--- Session started at 2026-06-29 14:30:00 ---
...
--- Session ended at 2026-06-29 14:45:32 ---
```

## Requirements

* Python 3.x
* Pynput Library

Install the required dependency using:

```bash
pip install pynput
```

## How to Run

```bash
python basic_keylogger.py
```

After execution:

1. The program starts listening for keyboard events.
2. Keystrokes are displayed in the console and saved to `keylog.txt`.
3. Press **ESC** to stop the keylogger.
4. You can also stop the program using **Ctrl + C**.

## Output File

All captured keystrokes are stored in:

```text
keylog.txt
```

The file contains timestamps and session details for each execution.

## Example Output

```text
==================================================
   BASIC KEYLOGGER - SCT_CS_4
   SkillCraft Cybersecurity Internship
==================================================
[!] DISCLAIMER: For educational use only.
[*] Logging keystrokes to: /path/to/keylog.txt
[*] Press ESC to stop.

--------------------------------------------------
[2026-06-29 14:35:12] h
[2026-06-29 14:35:13] e
[2026-06-29 14:35:14] l
[2026-06-29 14:35:15] l
[2026-06-29 14:35:16] o
[2026-06-29 14:35:17] [SPACE]
```
