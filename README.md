# Agent OS Windows installer

> A simplified installer / launcher for Agent OS by Builder Methods.

## 🚀 Overview

This repository provides a one-step PowerShell installer for Agent OS.  
It enables users to set up base files (`instructions`, `standards`, `commands`), download `config.yml`, and optionally enable **Claude Code** or **Cursor** support.

Goal: make it easy for anyone who clones this repo to install Agent OS without extra setup steps.

---

## ⚙️ Installation

```powershell
git clone <YOUR_REPO_URL>
cd <YOUR_REPO_FOLDER>
.\install.ps1 --claude-code --cursor
```

You can also use any of the flags:

`--overwrite-instructions` — Overwrites existing instructions folder

`--overwrite-standards` — Overwrites existing standards folder

`--overwrite-config` — Overwrites existing config.yml

`--claude-code` — Enables Claude Code support (downloads agent templates)

`--cursor` — Enables Cursor support
