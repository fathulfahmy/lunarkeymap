# Lunar Keymap

VS Code extension that brings a LunarVim-inspired, keyboard-driven workflow with Vim and Which Key keybindings.

## Table of Contents

- [Quick Start](#quick-start)
- [Keybindings](#keybindings)
  - [Buffers/Editors](#bufferseditors)
  - [Debug](#debug)
  - [Find & Replace](#find--replace)
  - [Git](#git)
  - [Insert](#insert)
  - [LSP](#lsp)
  - [Open](#open)
  - [Peek](#peek)
  - [Search](#search)
  - [Show](#show)
  - [Terminal](#terminal)
  - [UI toggles](#ui-toggles)
  - [Window](#window)
  - [Others](#others)
    - [Editor Navigation](#editor-navigation)
    - [Explorer Navigation](#explorer-navigation)
- [Configuration](#configuration)
  - [Default Settings](#default-settings)
  - [Change Shortcut](#change-shortcut)

## Quick Start

Install from the [Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=fathulfahmy.lunarkeymap) or [Open VSX Registry](https://open-vsx.org/extension/fathulfahmy/lunarkeymap).

## Keybindings

### Buffers/Editors

![Buffers/Editors](docs/buffers-editors.gif)

| Key | Features |
| --- | --- |
| `ctrl+space+b+b` | Show all buffers/editors |
| `ctrl+space+b+d` | Close active editor |
| `ctrl+space+b+h` | Move editor into left group |
| `ctrl+space+b+j` | Move editor into below group |
| `ctrl+space+b+k` | Move editor into above group |
| `ctrl+space+b+l` | Move editor into right group |
| `ctrl+space+b+x` | Close other editors |
| `ctrl+space+b+n` | Next editor |
| `ctrl+space+b+p` | Previous editor |
| `ctrl+space+b+N` | New untitled editor |
| `ctrl+space+b+u` | Reopen closed editor |
| `ctrl+space+b+y` | Copy buffer to clipboard |

### Debug

![Debug](docs/debug.gif)

| Key | Features |
| --- | --- |
| `ctrl+space+d+d` | Start debug |
| `ctrl+space+d+S` | Stop debug |
| `ctrl+space+d+c` | Continue debug |
| `ctrl+space+d+p` | Pause debug |
| `ctrl+space+d+r` | Run without debugging |
| `ctrl+space+d+R` | Restart debug |
| `ctrl+space+d+i` | Step into |
| `ctrl+space+d+s` | Step over |
| `ctrl+space+d+o` | Step out |
| `ctrl+space+d+b` | Toggle breakpoint |
| `ctrl+space+d+B` | Toggle inline breakpoint |
| `ctrl+space+d+j` | Jump to cursor |
| `ctrl+space+d+v` | REPL |
| `ctrl+space+d+w` | Focus on watch window |
| `ctrl+space+d+W` | Add to watch |

### Find & Replace

![Find & Replace](docs/find-replace.gif)

| Key | Features |
| --- | --- |
| `ctrl+space+f+f` | File |
| `ctrl+space+f+s` | Symbol |
| `ctrl+space+f+p` | Project |

### Git

![Git](docs/git.gif)

| Key | Features |
| --- | --- |
| `ctrl+space+g+a` | Stage |
| `ctrl+space+g+b` | Checkout |
| `ctrl+space+g+c` | Commit |
| `ctrl+space+g+d` | Delete Branch |
| `ctrl+space+g+f` | Fetch |
| `ctrl+space+g+F` | Pull From |
| `ctrl+space+g+h` | History |
| `ctrl+space+g+i` | Init |
| `ctrl+space+g+j` | Next Change |
| `ctrl+space+g+k` | Previous Change |
| `ctrl+space+g+m` | Merge |
| `ctrl+space+g+p` | Publish |
| `ctrl+space+g+P` | Pull |
| `ctrl+space+g+s` | Stash |
| `ctrl+space+g+t` | Create Tag |
| `ctrl+space+g+T` | Delete Tag |
| `ctrl+space+g+U` | Unstage |

### Insert

![Insert](docs/insert.gif)

| Key | Features |
| --- | --- |
| `ctrl+space+i+j` | Insert line below |
| `ctrl+space+i+k` | Insert line above |
| `ctrl+space+i+s` | Insert snippet |

### LSP

![LSP](docs/lsp.gif)

| Key | Features |
| --- | --- |
| `ctrl+space+l+;` | Refactor |
| `ctrl+space+l+a` | Auto Fix |
| `ctrl+space+l+d` | Definition |
| `ctrl+space+l+D` | Declaration |
| `ctrl+space+l+e` | Errors |
| `ctrl+space+l+f` | Format |
| `ctrl+space+l+i` | Implementation |
| `ctrl+space+l+l` | Code Lens |
| `ctrl+space+l+n` | Next Problem |
| `ctrl+space+l+N` | Next Problem (Project) |
| `ctrl+space+l+o` | Outline |
| `ctrl+space+l+p` | Prev Problem |
| `ctrl+space+l+P` | Prev Problem (Project) |
| `ctrl+space+l+q` | Quick Fix |
| `ctrl+space+l+r` | References |
| `ctrl+space+l+R` | Rename |
| `ctrl+space+l+v` | View All References |
| `ctrl+space+l+s` | Go To Symbol |
| `ctrl+space+l+S` | Show All Symbols |

### Open

![Open](docs/open.gif)

| Key | Features |
| --- | --- |
| `ctrl+space+o+d` | Directory |
| `ctrl+space+o+r` | Recent |
| `ctrl+space+o+f` | File |
| `ctrl+space+o+w` | Workspace |

### Peek

![Peek](docs/peek.gif)

| Key | Features |
| --- | --- |
| `ctrl+space+p+d` | Definition |
| `ctrl+space+p+D` | Declaration |
| `ctrl+space+p+i` | Implementation |
| `ctrl+space+p+p` | Toggle Focus |
| `ctrl+space+p+r` | References |
| `ctrl+space+p+t` | Type Definition |

### Search

![Search](docs/search.gif)

| Key | Features |
| --- | --- |
| `ctrl+space+s+f` | files |
| `ctrl+space+s+t` | text |

### Show

![Show](docs/show.gif)

| Key | Features |
| --- | --- |
| `ctrl+space+S+e` | Show explorer |
| `ctrl+space+S+s` | Show search |
| `ctrl+space+S+g` | Show source control |
| `ctrl+space+S+t` | Show test |
| `ctrl+space+S+r` | Show remote explorer |
| `ctrl+space+S+x` | Show extensions |
| `ctrl+space+S+p` | Show problem |
| `ctrl+space+S+o` | Show output |
| `ctrl+space+S+d` | Show debug console |

### Terminal

![Terminal](docs/terminal.gif)

| Key | Features |
| --- | --- |
| `ctrl+space+t+N` | New Terminal |
| `ctrl+space+t+t` | Toggle Terminal |
| `ctrl+space+t+T` | Focus Terminal |

### UI toggles

![UI toggles](docs/ui-toggles.gif)

| Key | Features |
| --- | --- |
| `ctrl+space+u+a` | Toggle activity bar visibility |
| `ctrl+space+u+b` | Toggle side bar visibility |
| `ctrl+space+u+j` | Toggle panel visibility |
| `ctrl+space+u+f` | Toggle full screen |
| `ctrl+space+u+s` | Select theme |
| `ctrl+space+u+m` | Toggle maximized panel |
| `ctrl+space+u+t` | Toggle tab visibility |

### Window

![Window](docs/window.gif)

| Key | Features |
| --- | --- |
| `ctrl+space+w+W` | Focus previous editor group |
| `ctrl+space+w+h` | Move editor group left |
| `ctrl+space+w+j` | Move editor group down |
| `ctrl+space+w+k` | Move editor group up |
| `ctrl+space+w+l` | Move editor group right |
| `ctrl+space+w+t` | Toggle editor group sizes |
| `ctrl+space+w+m` | Maximize editor group |
| `ctrl+space+w+M` | Maximize editor group and hide side bar |
| `ctrl+space+w+=` | Reset editor group sizes |
| `ctrl+space+w+z` | Combine all editors |
| `ctrl+space+w+d` | Close editor group |
| `ctrl+space+w+x` | Close all editor groups |

### Others

![Others](docs/others.gif)

| Key | Features |
| --- | --- |
| `ctrl+space+;` | Commands |
| `ctrl+space+/` | Comment |
| `ctrl+space+?` | View All References |
| `ctrl+space+e` | Toggle Explorer |
| `ctrl+space+h` | Split Horizontal |
| `ctrl+space+m` | minimap |
| `ctrl+space+v` | Split Vertical |
| `ctrl+space+x` | Extensions |
| `ctrl+space+z` | Toggle zen mode |

#### Editor Navigation

![Editor Navigation](docs/editor-navigation.gif)

| Key | Features | When |
| --- | --- | --- |
| `ctrl+h` | Move focus left |  |
| `ctrl+j` | Move focus down |  |
| `ctrl+k` | Move focus up |  |
| `ctrl+k` | Focus active editor group | Terminal focused |
| `ctrl+l` | Move focus right |  |
| `ctrl+l` | Focus active editor group | Side bar focused |
| `ctrl+j` | Next suggestion | Suggestions visible |
| `ctrl+k` | Previous suggestion | Suggestions visible |
| `ctrl+j` | Next quick open item | Quick Open |
| `ctrl+k` | Previous quick open item | Quick Open |
| `alt+j` | Focus terminal | Terminal not focused |
| `shift+ctrl+e` | Find with selection |  |
| `shift+;` | Previous suggestion | Tab completion on |
| `tab` | Next editor | Vim Normal mode |
| `shift+tab` | Previous editor | Vim Normal mode |
| `ctrl+shift+t` | Toggle panel |  |
| `ctrl+shift+t` | Focus terminal | Terminal not focused |
| `ctrl+shift+l` | Increase editor size |  |
| `ctrl+shift+h` | Decrease editor size |  |
| `ctrl+space` | Open shortcuts |  |

#### Explorer Navigation

![Explorer Navigation](docs/explorer-navigation.gif)

| Key | Features |
| --- | --- |
| `ctrl+e` | Open explorer |
| `h` | Collapse list |
| `j` | Move down |
| `k` | Move up |
| `l` | Select list item |
| `o` | Toggle expand |
| `a` | Add new file |
| `shift+a` | Add new folder |
| `r` | Rename file |
| `enter` | Select file |
| `d` | Delete file |
| `y` | Copy file |
| `x` | Cut file |
| `p` | Paste file |
| `v` | Open to side |

## Configuration

### Default Settings

```json
{
  "vim.useSystemClipboard": true,
  "vim.useCtrlKeys": true,
  "vim.easymotion": true,
  "vim.incsearch": true,
  "vim.hlsearch": true,
  "vim.sneak": true,
  "vim.handleKeys": {
    "<C-space>": false,
    "<C-e>": false,
    "<C-h>": false,
    "<C-j>": false,
    "<C-k>": false,
    "<C-l>": false,
    "<C-d>": true
  },
  "whichkey.sortOrder": "alphabetically"
}
```

### Change Shortcut

1. Open the command palette (`ctrl+shift+p`) and open Keyboard Shortcuts (JSON).
2. Add your keybinding, replacing `ctrl+space` with your preferred shortcut (for example `ctrl+w`):

```json
[
  {
    "key": "ctrl+space",
    "command": "whichkey.show"
  }
]
```

3. Save the file (`ctrl+s`).
4. Open the command palette (`ctrl+shift+p`) and open User Settings (JSON).
5. Add the matching key to `vim.handleKeys`, replacing `<C-space>` with your shortcut (for example `<C-w>`):

```json
"vim.handleKeys": {
  "<C-space>": false
}
```

6. Save the user settings (`ctrl+s`).

## Communication

[GitHub Discussions](https://github.com/fathulfahmy/lunarkeymap/discussions) and [LinkedIn](https://www.linkedin.com/in/fathulfahmy) are available.

## Contributing

Contributions Welcome! You can contribute in the following ways.

- Create an Issue - [Propose a new feature](https://github.com/fathulfahmy/lunarkeymap/issues/new?template=feature-request.yml). [Report a bug](https://github.com/fathulfahmy/lunarkeymap/issues/new?template=bug-report.yml).
- Share - Share your thoughts on blog, social media, and others.
- Sponsor - Support the maintainers through GitHub Sponsors: [@fathulfahmy](https://github.com/sponsors/fathulfahmy).

For more details, see [CONTRIBUTING.md](CONTRIBUTING.md).

## Contributors

Thanks to [all contributors](https://github.com/fathulfahmy/lunarkeymap/graphs/contributors)!

## Authors

[Fathul Fahmy](https://github.com/fathulfahmy)

## License

Distributed under the MIT License. See [LICENSE](LICENSE) for more information.
