# Neovim Configuration

A modern, fast, and feature-rich Neovim setup built to surpass VS Code — powered by [lazy.nvim](https://github.com/folke/lazy.nvim).

---

## ✨ Features

| Category | Plugin | Description |
|----------|--------|-------------|
| **Package Manager** | lazy.nvim | Fast plugin manager with lazy loading |
| **File Tree** | nvim-tree | VS Code-like file explorer |
| **Fuzzy Finder** | Telescope + fzf | Find files, grep, buffers, symbols |
| **LSP** | nvim-lspconfig + Mason | Auto-install language servers |
| **Completion** | nvim-cmp + LuaSnip | Intellisense-style completion |
| **AI Completion** | Codeium | Free GitHub Copilot alternative |
| **Syntax** | Treesitter | Accurate syntax highlighting |
| **Formatting** | conform.nvim | Auto-format on save |
| **Git** | Neogit + Gitsigns + Diffview | Full Git UI inside Neovim |
| **File Bookmarks** | Harpoon 2 | Instant jump between key files |
| **Jump Motion** | flash.nvim | Jump anywhere in 2-3 keystrokes |
| **Find & Replace** | nvim-spectre | Project-wide regex find & replace |
| **Code Folding** | nvim-ufo | Beautiful smart code folding |
| **Color Preview** | nvim-colorizer | Show `#hex` colors inline |
| **TODO Highlights** | todo-comments | Highlight TODO/FIXME/NOTE in code |
| **Statusline** | lualine | Fast, informative status bar |
| **Bufferline** | bufferline.nvim | VS Code-style tab bar |
| **Terminal** | toggleterm | Floating/split terminal |
| **Diagnostics** | trouble.nvim | Pretty diagnostics panel |
| **Dashboard** | alpha-nvim | Startup screen with quick actions |
| **Session** | auto-session | Auto save/restore sessions |
| **UI** | noice.nvim + nvim-notify | Beautiful cmdline, messages, notifications |
| **Autopairs** | nvim-autopairs | Auto-close `()`, `[]`, `{}`, `""` |
| **Comments** | Comment.nvim | Smart code commenting |
| **Surround** | nvim-surround | Surround text with brackets/quotes |
| **Indent Guides** | indent-blankline | Visual indent guides with scope |
| **Keybinding Help** | which-key | Popup showing available keymaps |
| **Theme** | tokyonight.nvim | Beautiful dark colorscheme |
| **Transparency** | transparent.nvim | Toggle transparent background |

---

## 📁 File Structure

```
~/.config/nvim/
├── init.lua                  # Entry point
├── KEYBINDINGS.txt           # Full keybinding reference
├── README.md                 # This file
├── lazy-lock.json            # Plugin version lock file
└── lua/
    ├── settings.lua          # Core Neovim options
    ├── keymaps.lua           # All keybindings
    ├── plugins.lua           # Plugin declarations (lazy.nvim)
    └── config/
        ├── alpha.lua         # Dashboard
        ├── autopairs.lua     # Auto bracket closing
        ├── bufferline.lua    # Tab bar
        ├── colorizer.lua     # Inline color preview
        ├── completion.lua    # Autocompletion (nvim-cmp)
        ├── conform.lua       # Code formatting
        ├── flash.lua         # Jump motion
        ├── gitsigns.lua      # Git hunk signs
        ├── harpoon.lua       # File bookmarks
        ├── indent-blankline.lua  # Indent guides
        ├── lsp.lua           # Language server setup
        ├── lualine.lua       # Status line
        ├── model.lua         # (template) AI model integration
        ├── neogit.lua        # Git UI + Diffview
        ├── noice.lua         # Better UI messages
        ├── nvim-tree.lua     # File explorer
        ├── session.lua       # Session management
        ├── spectre.lua       # Find & replace
        ├── telescope.lua     # Fuzzy finder
        ├── todo-comments.lua # TODO highlights
        ├── toggleterm.lua    # Terminal
        ├── transparent.lua   # Transparency
        ├── treesitter.lua    # Syntax highlighting
        ├── trouble.lua       # Diagnostics panel
        ├── ufo.lua           # Code folding
        └── which-key.lua     # Keybinding hints
```

---

## ⚡ Requirements

- **Neovim** >= 0.11
- **Git**
- **Node.js** (for `ts_ls`, `html`, `cssls`, `jsonls`)
- **Python 3** (for `pyright`)
- **A Nerd Font** (for icons — recommended: [JetBrainsMono Nerd Font](https://www.nerdfonts.com/))
- **ripgrep** (`rg`) — for Telescope live grep
- **fd** — for Telescope file finding (optional but faster)

---

## 🚀 Installation

```bash
# Backup existing config (if any)
mv ~/.config/nvim ~/.config/nvim.bak

# Clone this config
git clone <your-repo-url> ~/.config/nvim

# Start Neovim — lazy.nvim will auto-install all plugins
nvim
```

After first launch:
1. Wait for all plugins to install (`:Lazy` to check)
2. Run `:Codeium Auth` to authenticate AI completion
3. Run `:Mason` to verify LSP servers are installed
4. Install formatters: `:MasonInstall stylua prettierd black isort shfmt`

---

## 🔤 Language Servers (Auto-installed)

| Server | Language |
|--------|----------|
| `lua_ls` | Lua |
| `pyright` | Python |
| `ts_ls` | TypeScript / JavaScript |
| `html` | HTML |
| `cssls` | CSS / SCSS |
| `jsonls` | JSON |
| `bashls` | Bash / Shell |
| `clangd` | C / C++ |

> To add Go or Rust: uncomment `gopls` / `rust_analyzer` in `lua/config/lsp.lua` after installing Go/Rust.

---

## ⌨️ Key Keybindings

> See `KEYBINDINGS.txt` for the full reference. Open it with `:e ~/.config/nvim/KEYBINDINGS.txt`

### Essential

| Key | Action |
|-----|--------|
| `<Space>` | Leader key |
| `<Space>e` | Toggle file tree |
| `<Space>sf` | Find files |
| `<Space>sg` | Search text in project |
| `<C-s>` | Save file |
| `<C-w>` | Close buffer tab |
| `<C-t>` | Toggle terminal |
| `K` | Hover docs / peek fold |

### Harpoon (instant file switching)

| Key | Action |
|-----|--------|
| `<Space>ha` | Add file to harpoon |
| `<Space>hh` | Open harpoon menu |
| `<Space>1-4` | Jump to harpooned file 1-4 |

### Flash (jump anywhere)

| Key | Action |
|-----|--------|
| `s` | Flash jump (type chars to jump) |
| `S` | Flash treesitter select |

### Git

| Key | Action |
|-----|--------|
| `<Space>gg` | Open Neogit UI |
| `<Space>gd` | Open diff view |
| `<Space>gh` | File git history |
| `]h` / `[h` | Next / prev git hunk |
| `<Space>hs` | Stage hunk |

### AI Completion (Codeium)

| Key | Action |
|-----|--------|
| `<M-l>` | Accept AI suggestion |
| `<M-]>` | Next suggestion |
| `<M-[>` | Previous suggestion |
| `<C-]>` | Dismiss suggestion |

---

## 🎨 Theme

Using **Tokyo Night** (night variant) with transparent background support.

Toggle transparency: `:TransparentToggle`

---

## 🔧 Customization

- **Add a language server**: Edit `lua/config/lsp.lua` → add to `ensure_installed` and `lsp_servers`
- **Add a formatter**: Edit `lua/config/conform.lua` → add to `formatters_by_ft`
- **Add a plugin**: Edit `lua/plugins.lua` → add a new entry, create `lua/config/yourplugin.lua`
- **Change keybindings**: Edit `lua/keymaps.lua`
- **Change settings**: Edit `lua/settings.lua`

---

## 💡 Tips — Being Faster Than VS Code

| Technique | Keys | What it does |
|-----------|------|--------------|
| **Harpoon** | `<Space>ha` → `<Space>1` | Bookmark 4 files, jump instantly |
| **Flash jump** | `s` + 2 chars | Jump anywhere on screen in <1 second |
| **Macros** | `qq` → edit → `q` → `@q` | Record & replay any sequence of edits |
| **Marks** | `ma` → `\`a` | Set a mark, jump back instantly |
| **Motions** | `ci"`, `da(`, `yip` | Edit inside/around text objects |
| **Telescope grep** | `<Space>sg` | Search any text across entire project |
| **Spectre replace** | `<Space>sr` | Project-wide find & replace with regex |
| **Multi-change** | `*` → `cgn` → `.` | Change all occurrences one by one |
| **Quick fix** | `:%s/old/new/g` | Replace all in file instantly |

---

*Built with ❤️ using Neovim + lazy.nvim*
