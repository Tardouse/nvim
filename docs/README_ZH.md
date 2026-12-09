# Nvim Config

[English](../README.md)

我的个人 Neovim 配置。以 Lua 编写，使用 lazy.nvim 管理插件，主要用于代码编辑、Git 操作以及 Markdown 和 LaTeX 写作。

## 安装

### 首次启动前手动安装

请先安装以下依赖，并确保命令可从 `PATH` 找到。

| 用途 | 依赖 |
| --- | --- |
| 启动和安装插件 | Neovim 0.12.3+、Git、`make`、C 编译器（如 GCC 或 Clang） |
| 下载安装包和解析器 | `curl`、`tar`、`unzip`、`gzip`，以及通过系统包管理器安装的 `tree-sitter-cli` 0.26.1+（命令为 `tree-sitter`） |
| 构建 Tailwind 排序插件和安装语言服务器 | Node.js、npm |
| Python 集成 | Google 翻译后端用到 Python 3，Mason 安装 Python 工具用到 `venv`。UltiSnips 和 Wilder 依赖 `pynvim`，可用系统包管理器或 `pipx install pynvim` 安装 |
| 文件查找和全文搜索 | `fd`、`ripgrep`（`rg`）、`fzf` |
| 跨会话保存剪贴板历史 | 系统 SQLite 共享库（Linux 通常为 `libsqlite3`），供 Neoclip 使用 |

### 按功能手动安装

| 功能 | 需要安装的工具 |
| --- | --- |
| 浮窗文件管理 | Yazi 的 `yazi` 和 `ya`，两者使用相同版本 |
| Git 界面 | `lazygit`。如需让 LazyGit 在当前 Neovim 实例中打开文件，可安装 `neovim-remote`（`nvr`） |
| Tagbar 符号列表 | Universal Ctags（`ctags`） |
| Fcitx5 输入法联动 | Fcitx5（包含 `fcitx5-remote`）。`init.lua` 会在启动时调用该命令 |
| Linux 剪贴板与 Markdown 截图上传 | Wayland 使用 `wl-clipboard`（`wl-copy`、`wl-paste`），X11 使用 `xclip`。SSH 会话的文本剪贴板使用 OSC 52 |
| Markdown 浏览器预览 | 默认浏览器命令为 `google-chrome-stable`，可在 Markdown 插件配置中更换。预编译预览程序下载不可用时，需要 Rust 工具链（`cargo`）从源码构建 |
| Markdown 图片上传 | PicGo CLI（`picgo`），并配置图床 |
| LaTeX 编译和 PDF 跳转 | TeX 发行版（如 TeX Live）、`latexmk`，以及用于 SyncTeX 的 Zathura 和对应的 PDF 后端 |
| Python 调试 | 调试适配器使用启动 Neovim 时已激活的 Conda 或虚拟环境里的 Python，未激活时使用 `/usr/bin/python`。在适配器实际使用的解释器中安装 `debugpy`，例如在激活环境后运行 `python -m pip install debugpy` |
| Ansible 校验 | Ansible（`ansible`）和 `ansible-lint` |
| 以管理员权限读写文件 | `sudo`，供 `:SudaRead` 和 `:SudaWrite` 使用 |
| 终端图标 | Nerd Font，在终端中选用该字体 |

Conform 使用以下格式化器，可按编辑的语言单独安装。使用 Mason 安装时，请在 `:Mason` 中手动选择对应软件包。

| 文件类型 | 命令 |
| --- | --- |
| Lua | `stylua` |
| Python | `ruff` |
| JavaScript、TypeScript、JSON | `prettier` |
| Go | `gofmt`（随 Go 工具链提供） |
| LaTeX | `latexindent` |

### 部署配置

已有 Neovim 配置时，请先备份并移走原目录。下面的命令使用 Neovim 默认配置路径规则，并为持久化撤销记录创建目录。

```sh
nvim_config_dir="${XDG_CONFIG_HOME:-$HOME/.config}/nvim"
mkdir -p "$(dirname "$nvim_config_dir")" "$HOME/.local/.nvim_redo"
git clone https://github.com/Tardouse/nvim.git "$nvim_config_dir" &&
    cp "$nvim_config_dir/lua/config/secrets.lua.example" "$nvim_config_dir/lua/config/secrets.lua" &&
    nvim
```

翻译和 Markdown 插件在启动时读取 `lua/config/secrets.lua`，因此需要先复制模板再启动。只使用基础功能时，保留模板内容即可。实际密钥填写在本地文件中，Git 已忽略该文件。

- 翻译默认使用 Google 后端，目标语言为简体中文。使用 OpenAI 后端时，在本地文件中填写 `openai`，并切换插件的 `backend`。[翻译配置](../lua/plugins/translate.lua)
- 使用 PicGo 上传图片时，在本地文件中填写 `picgo` 的图床配置。[配置模板](../lua/config/secrets.lua.example)

### 自动安装的组件

首次启动需要联网。配置会引导安装 lazy.nvim 并下载启用的插件，nvim-treesitter 会安装配置中列出的解析器。

Mason 会安装 Bash、Biome、Lua、JSON、HTML、Docker、Ansible、LaTeX、YAML、TOML 和 TypeScript 语言服务器。需要 Python LSP 时，可通过 `:MasonInstall basedpyright` 或 `:MasonInstall pyright` 安装。

首次加载 Python 调试插件时，Mason 也会确保安装它管理的 `debugpy`。上表中的启动调试配置会调用实际选定的 Python 解释器，请在该解释器中安装相同模块。

## 功能

| 功能 | 当前配置 |
| --- | --- |
| 搜索与导航 | Telescope 查找文件、缓冲区和历史记录，fzf-lua 搜索文件内容，Flash 在缓冲区内跳转 |
| 文件与 Git | NERDTree 浏览目录，Yazi 在浮窗中管理文件，Gitsigns 查看修改和行归属，LazyGit 打开 Git 界面 |
| 语法与语言服务 | Tree-sitter 提供高亮、缩进和上下文显示，Neovim 的 LSP 提供诊断、定义跳转和代码操作 |
| 补全与格式化 | nvim-cmp 和 UltiSnips 提供补全及代码片段。Conform 的保存时格式化默认关闭 |
| Python 调试 | nvim-dap 和 DAP UI 支持断点、单步和变量检查 |
| Markdown | md-tool.nvim 提供编辑器内渲染、浏览器预览、表格、目录、列表续写和图片上传。预览默认监听 `127.0.0.1:4399` |
| LaTeX | Texlab 和 VimTeX 提供 LaTeX 编辑、编译和 PDF 跳转 |
| 界面与输入 | 默认主题为 Aurora。Fcitx5 联动会在离开插入模式时关闭中文输入法，再次进入时恢复 |

## 常用快捷键

`<leader>` 是空格键，`<C-…>` 表示 Ctrl，`<M-…>` 表示 Alt 或 Meta。

| 按键 | 操作 |
| --- | --- |
| `<leader>tf` / `<leader>tb` | 查找文件 / 列出缓冲区 |
| `<leader>tz` / `<C-f>` | 搜索文件内容 / 在当前缓冲区内模糊搜索 |
| `<C-t>` / `<M-o>` | 切换 NERDTree / 在当前文件位置打开 Yazi |
| `<C-l>` / `<leader>aw` | 跳转到定义 / 执行代码操作，需要当前缓冲区已连接 LSP |
| `<leader>ff` / `<leader>fc` | 格式化文件或选区 / 切换 Conform 保存时格式化 |
| `<leader>lz` / `<leader>gb` | 打开 LazyGit / 查看当前行的 Git 提交信息 |
| `<leader>ob` / `<leader>os` | 切换断点 / 启动或继续调试 |
| `<leader>mp` / `<leader>mg` | 切换 Markdown 浏览器预览 / 生成目录 |
| `<leader>lb` / `<leader>ls` | 编译 LaTeX / 将源码位置同步到 PDF |
| `<leader>ts` | 翻译当前行或选中的文本 |
| `f` / `tu` | Flash 跳转 / 显示撤销树 |

索引中部分条目较旧，搜索与文件管理的当前绑定见上表。可用 `:verbose nmap <leader>tz` 查询映射来源。[快捷键索引](../doc/keymaps.md)

## 目录结构

| 路径 | 用途 |
| --- | --- |
| [`init.lua`](../init.lua) | 启动入口和 Fcitx5 输入法联动 |
| [`lua/defaults.lua`](../lua/defaults.lua) | 编辑选项、持久化撤销和剪贴板 |
| [`lua/keymaps.lua`](../lua/keymaps.lua) | Leader 键和全局映射 |
| [`lua/plugins.lua`](../lua/plugins.lua) | 安装 lazy.nvim 并注册启用的插件模块 |
| [`lua/plugins/`](../lua/plugins/) | 按功能组织的插件配置和插件快捷键 |
| [`lsp/`](../lsp/) | 各语言服务器的本地配置和 LaTeX 格式化规则 |
| [`lazy-lock.json`](../lazy-lock.json) | 固定插件版本 |

## 更新与排查

- `:Lazy` 查看插件加载和构建状态，`:Lazy update` 更新插件，`:Lazy restore` 恢复到锁文件记录的版本。
- `:Mason` 查看语言服务器和调试适配器的安装状态，`:checkhealth vim.lsp` 查看启用的服务配置和运行中的客户端。
- `:TSUpdate` 更新已安装的解析器，`:ConformInfo` 查看当前缓冲区使用的格式化器和缺失的命令。
- `:checkhealth` 检查 Neovim 环境。代码片段无法使用时，可用 `:checkhealth vim.provider` 检查 Python provider。

<p align="center">
  <img src="https://drive.little-shu.com/d/imgs/Tardouse.png" alt="Tardouse logo" width="160">
</p>
