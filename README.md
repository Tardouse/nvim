# Nvim Config

[简体中文](docs/README_ZH.md)

My personal Neovim configuration for code editing, Git, and writing in Markdown and LaTeX. It is written in Lua and uses lazy.nvim to manage plugins.

## Installation

### Install manually before the first launch

Install the following dependencies and make sure the commands are available on your `PATH`.

| Purpose | Dependencies |
| --- | --- |
| Neovim and native plugin builds | Neovim 0.12.3+, Git, `make`, and a C compiler such as GCC or Clang |
| Package and parser installation | `curl`, `tar`, `unzip`, `gzip`, and `tree-sitter-cli` 0.26.1+ from your system package manager. The CLI command is `tree-sitter` |
| Tailwind sorter build and language server installation | Node.js and npm |
| Python integration | Python 3 runs the Google translation backend. Mason uses Python's `venv` to install Python tools. UltiSnips and Wilder use `pynvim`, available through your package manager or `pipx install pynvim` |
| File and text search | `fd`, `ripgrep` (`rg`), and `fzf` |
| Persistent yank history | The system SQLite shared library (usually `libsqlite3` on Linux), used by Neoclip |

### Install manually for the features you use

| Feature | Dependencies |
| --- | --- |
| Floating file manager | Yazi's `yazi` and `ya` commands at the same version |
| Git interface | `lazygit`. Install `neovim-remote` (`nvr`) if you want LazyGit to open files in the current Neovim instance |
| Tagbar symbol outline | Universal Ctags (`ctags`) |
| Fcitx5 input switching | Fcitx5, which provides `fcitx5-remote`. `init.lua` calls it at startup |
| Linux clipboard and Markdown screenshot upload | `wl-clipboard` (`wl-copy` and `wl-paste`) on Wayland, or `xclip` on X11. SSH sessions use OSC 52 for the text clipboard |
| Markdown browser preview | The browser command defaults to `google-chrome-stable` and can be changed in the Markdown plugin settings. The build hook needs the Rust toolchain (`cargo`) if it cannot download the prebuilt preview binary |
| Markdown image uploads | PicGo CLI (`picgo`) and a configured image host |
| LaTeX compilation and PDF navigation | A TeX distribution such as TeX Live, `latexmk`, and Zathura with a PDF backend for SyncTeX |
| Python debugging | The adapter uses Python from the Conda or virtual environment active when Neovim starts, falling back to `/usr/bin/python`. Install `debugpy` for that interpreter. In an active environment, run `python -m pip install debugpy` |
| Ansible validation | Ansible (`ansible`) and `ansible-lint` |
| Reading and writing files with elevated permissions | `sudo` for `:SudaRead` and `:SudaWrite` |
| Terminal icons | A Nerd Font selected in your terminal |

Conform uses the formatters below. Install the ones you need through your package manager or select the available packages in `:Mason`.

| File type | Command |
| --- | --- |
| Lua | `stylua` |
| Python | `ruff` |
| JavaScript, TypeScript, JSON | `prettier` |
| Go | `gofmt` (included with the Go toolchain) |
| LaTeX | `latexindent` |

### Set up the configuration

If you already have a Neovim configuration, back it up and move it aside first. These commands use Neovim's default configuration path and create the directory for persistent undo history.

```sh
nvim_config_dir="${XDG_CONFIG_HOME:-$HOME/.config}/nvim"
mkdir -p "$(dirname "$nvim_config_dir")" "$HOME/.local/.nvim_redo"
git clone https://github.com/Tardouse/nvim.git "$nvim_config_dir" &&
    cp "$nvim_config_dir/lua/config/secrets.lua.example" "$nvim_config_dir/lua/config/secrets.lua" &&
    nvim
```

The translation and Markdown plugin specs read `lua/config/secrets.lua` during startup, so copy the template before launching Neovim. You can leave the placeholders as they are for basic use. Keep real credentials in the local file, which Git ignores.

- Translation uses the Google backend and targets Simplified Chinese by default. To use OpenAI, fill in `openai` in the local file and change the plugin's `backend`. [Translation settings](lua/plugins/translate.lua)
- For PicGo image uploads, configure the `picgo` section with your image host. [Secrets template](lua/config/secrets.lua.example)

### Components installed automatically

The first launch needs an internet connection. The configuration bootstraps lazy.nvim to download the enabled plugins, and nvim-treesitter installs the configured parsers.

Mason installs the language servers for Bash, Biome, Lua, JSON, HTML, Docker, Ansible, LaTeX, YAML, TOML, and TypeScript. For Python language support, run `:MasonInstall basedpyright` or `:MasonInstall pyright`.

Mason also installs its own copy of `debugpy` when the debugger first loads. The launch configuration invokes `debugpy` through the Python interpreter selected above, so that interpreter needs the module installed as well.

## Features

| Feature | Configuration |
| --- | --- |
| Search and navigation | Telescope finds files, buffers, and recent files. fzf-lua searches file contents, and Flash jumps within a buffer |
| Files and Git | NERDTree browses directories, Yazi opens a floating file manager, Gitsigns shows changes and blame, and LazyGit opens a Git interface |
| Syntax and language services | Tree-sitter provides highlighting, indentation, and context. Neovim LSP provides diagnostics, definition jumps, and code actions |
| Completion and formatting | nvim-cmp and UltiSnips provide completions and snippets. Conform's format-on-save starts disabled |
| Python debugging | nvim-dap and DAP UI support breakpoints, stepping, and variable inspection |
| Markdown | md-tool.nvim provides in-editor rendering, browser preview, table editing, a table of contents, list continuation, and image uploads. The preview listens on `127.0.0.1:4399` by default |
| LaTeX | Texlab and VimTeX support editing, compilation, and PDF navigation |
| Appearance and input | Aurora is the default theme. Fcitx5 integration closes the Chinese input method on leaving Insert mode and restores it on re-entry |

## Common keymaps

`<leader>` is Space, `<C-…>` means Ctrl, and `<M-…>` means Alt or Meta.

| Key | Action |
| --- | --- |
| `<leader>tf` / `<leader>tb` | Find files / List buffers |
| `<leader>tz` / `<C-f>` | Search file contents / Fuzzy-search the current buffer |
| `<C-t>` / `<M-o>` | Toggle NERDTree / Open Yazi at the current file |
| `<C-l>` / `<leader>aw` | Go to definition / Show code actions when an LSP client is attached |
| `<leader>ff` / `<leader>fc` | Format the file or selection / Toggle Conform's format-on-save |
| `<leader>lz` / `<leader>gb` | Open LazyGit / Show Git blame for the current line |
| `<leader>ob` / `<leader>os` | Toggle breakpoint / Start or continue debugging |
| `<leader>mp` / `<leader>mg` | Toggle Markdown browser preview / Generate a table of contents |
| `<leader>lb` / `<leader>ls` | Compile LaTeX / Jump from the source to the PDF |
| `<leader>ts` | Translate the current line or selection |
| `f` / `tu` | Flash jump / Toggle the undo tree |

Some entries in the keymap reference are older. The table above shows the current search and file manager bindings. Use `:verbose nmap <leader>tz` to see where a mapping is defined. [Keymap reference](doc/keymaps.md)

## Repository layout

| Path | Purpose |
| --- | --- |
| [`init.lua`](init.lua) | Startup entry point and Fcitx5 integration |
| [`lua/defaults.lua`](lua/defaults.lua) | Editor options, persistent undo, and clipboard |
| [`lua/keymaps.lua`](lua/keymaps.lua) | Leader key and global mappings |
| [`lua/plugins.lua`](lua/plugins.lua) | lazy.nvim bootstrap and enabled plugin modules |
| [`lua/plugins/`](lua/plugins/) | Plugin settings and keymaps |
| [`lsp/`](lsp/) | Local language server settings and LaTeX formatting rules |
| [`lazy-lock.json`](lazy-lock.json) | Pinned plugin versions |

## Updates and troubleshooting

- Use `:Lazy` to inspect plugin and build status, `:Lazy update` to update plugins, and `:Lazy restore` to restore the versions in the lockfile.
- Use `:Mason` to inspect language server and debug adapter installations, and `:checkhealth vim.lsp` to see enabled configurations and running clients.
- Use `:TSUpdate` to update installed parsers and `:ConformInfo` to see the current buffer's formatters and missing commands.
- Use `:checkhealth` to check the Neovim environment. For snippet issues, use `:checkhealth vim.provider` to check the Python provider.

<p align="center">
  <img src="https://drive.little-shu.com/d/imgs/Tardouse.png" alt="Tardouse logo" width="160">
</p>
