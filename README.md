# VS Code Git Shortcuts

This repository contains custom keyboard shortcuts for speeding up Git workflow in Visual Studio Code.  
With these keybindings, you can stage, commit, and sync changes without touching the mouse.

---

## 🚀 Shortcuts Setup

1. Open **Keyboard Shortcuts** in VS Code:
   - Windows/Linux: `Ctrl + K Ctrl + S`
   - Mac: `Cmd + K Cmd + S`

2. Add the following commands with your preferred keybindings:

| Action            | Command       | Suggested Shortcut |
|-------------------|--------------|--------------------|
| Stage All Changes | `git.stageAll` | `Ctrl + Alt + S` |
| Commit            | `git.commit`   | `Ctrl + Alt + C` |
| Sync (Push+Pull)  | `git.sync`     | `Ctrl + Alt + Y` |

---

## 📂 keybindings.json Example

```json
[
  {
    "key": "ctrl+alt+s",
    "command": "git.stageAll"
  },
  {
    "key": "ctrl+alt+c",
    "command": "git.commit"
  },
  {
    "key": "ctrl+alt+y",
    "command": "git.sync"
  }
]
