## 📥 Installation

### Prerequisites

-   [NeoVim](https://neovim.io/) - hyperextensible Vim-based text editor
-   [coc.nvim](https://github.com/neoclide/coc.nvim) - Intellisense engine for Vim8 & Neovim

### Install

```vim
:CocInstall coc-discord-rpc
```

## 🤖 Commands
To use the extension commands, you need to use:
```vim
:CocCommand <command>
```

### Available Commands:
| Command          | Description                           |
| ---------------- | ------------------------------------- |
| `rpc.disconnect` | Disconnects you from Discord Gateway  |
| `rpc.reconnect`  | Reconnects you to Discord Gateway     |
| `rpc.version`    | Returns extension's version           |
| `rpc.enable`     | Enables RPC in the current workspace  |
| `rpc.disable`    | Disables RPC in the current workspace |