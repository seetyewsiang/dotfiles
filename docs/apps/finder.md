# Finder

Finder's own settings aren't managed here. What is managed is a **New
File** Quick Action, the file counterpart of New Folder. (The **Open in VS
Code** Quick Action is on the [Visual Studio Code](vscode.md) page.)

| File | Source in this repo |
| --- | --- |
| `~/Library/Services/New File.workflow` | [`home/private_Library/private_Services/private_New File.workflow`](../../home/private_Library/private_Services/private_New%20File.workflow) |
| Turning it on | [`home/.chezmoiscripts/run_onchange_after_40-macos-defaults.sh`](../../home/.chezmoiscripts/run_onchange_after_40-macos-defaults.sh) |

## New File

Right-click a folder in Finder and choose **Quick Actions → New File**
(also under **Services**, and in Finder's preview pane). It creates an
empty `untitled.txt` in that folder, or `untitled 2.txt` and so on if the
name is taken, selects it, and starts renaming it. Right-click a file to
create the new file beside it.

It's an Automator Quick Action that runs a zsh script, which creates the
file and then runs AppleScript to select it in Finder and press Return.

Limits:

- **Not on a window's empty space.** Quick Actions only appear when you
  right-click an item, so it isn't in the menu next to New Folder. Only
  Finder Sync extensions, which are compiled apps, can add items there.
- **Renaming needs Accessibility permission.** Pressing Return is done
  through System Events. The first time, macOS asks to allow it; if it
  doesn't start renaming, turn on the app that ran it in System Settings →
  Privacy & Security → Accessibility. Without it, the file is still
  created and selected.
- **Packages count as folders.** Right-clicking an app or other bundle
  creates the file inside it.

A keyboard shortcut can be set in System Settings → Keyboard → Keyboard
Shortcuts → Services → Files and Folders → New File.

The defaults script turns it on the same way as Open in VS Code (see
[why](vscode.md#why-a-script-turns-it-on)). To edit it, open the
`.workflow` in Automator, save, then
`chezmoi re-add "$HOME/Library/Services/New File.workflow"`.
