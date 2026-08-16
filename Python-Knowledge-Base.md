# Development Environment Setup — Python & VS Code

A quick reference for setting up the local Python development environment on Windows.

This page is intentionally kept as a **practical setup reference**. Detailed Python concepts and engineering knowledge belong in the main Engineering Knowledge Base repository.

---

## 1. Install Python

Download Python from the official Python website:

[Python for Windows — Official Downloads](https://www.python.org/downloads/windows/)

### Recommended approach

For current Windows installations, use the **Python Install Manager** provided by Python.

Python's official documentation recommends the Install Manager for obtaining and managing Python runtimes on Windows.

After installation, open PowerShell or Command Prompt and verify Python:

```powershell
python --version
```
```Verfiy pip:
python -m pip --version
```
---
# 2. Install Visual Studio Code

## 2.1 Download VS Code

Download Visual Studio Code from the official Microsoft website:

[https://code.visualstudio.com/](https://code.visualstudio.com/)

Select the **Windows** download.

---

## 2.2 Install VS Code

Run the downloaded installer.

For a normal personal development environment, the **User Setup** installation is recommended.

Follow the installation wizard.

During installation, review the available additional options.

Recommended options include:

- Add "Open with Code" action to Windows Explorer
- Add "Open with Code" action to Windows Explorer file context menu
- Add VS Code to the PATH

Once installation is completed, add the Python Extension from Marketplace in VS Code. 

---
## 🗝️ Shortcut Keys

Open Command Section:
* Shift + Ctrl + P
* Search: Preferences: Open Keyboard Shortcuts 
* Search for the Shortcut e.g. Run Python File
* To add a Shortcut key, "double click" Keybinding and select the key combination --> Enter

---

## 🌍 Recommended Plug-ins

* One Dark Pro - Atom's iconic One Dark theme, and one of the most installed themes.
* Prism Brackets – Rainbow Bracket Highlighter for VS Code
* Material Icon Theme
* autopep8 - The autopep8 extension for Visual Studio Code provides formatting support for your Python files (recommended for Best coding Practices)

Open Command Section:
* Shift + Ctrl + P
* Format Document
