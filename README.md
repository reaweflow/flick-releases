# Flick Releases

Public distribution channel hosting signed and notarized macOS builds for **Flick** (used by in-app update checks).

- Download the latest `.dmg` from [Releases](https://github.com/reaweflow/flick-releases/releases/latest).
- `.zip` and `.zip.sig` assets are consumed automatically by Flick's built-in updater.

## 接入 AI Agent / Connect AI agents

Flick 0.1.12 起内置 `flick` 命令行工具和 MCP Server，Agent 可以搜索剪贴板历史、修改设置、识别文字、翻译、管理窗口等，不需要另外安装。

1. 把 Flick 放进「应用程序」文件夹并打开。
2. 打开「设置 › CLI 与 Agent」，开启「允许 CLI 与 Agent 访问」。新安装默认关闭。
3. 复制「给 AI 的接入提示词」，粘贴给这台 Mac 上的 Agent，它会自己完成接入。

也可以手动配置。

Flick 0.1.12 and later include the `flick` command and an MCP server. Turn on **Settings › CLI & Agents › Allow CLI & agent access**, then copy the setup prompt from that page into your agent, or configure it by hand.

**Claude Code**

```sh
claude mcp add --scope user flick -- /Applications/Flick.app/Contents/Helpers/flick mcp --mode meta --format toon
```

**Cursor / HappyClaw / other apps (`mcp.json`)**

```json
{
  "mcpServers": {
    "flick": {
      "command": "/Applications/Flick.app/Contents/Helpers/flick",
      "args": ["mcp", "--mode", "meta", "--format", "toon"]
    }
  }
}
```

**Skill (`SKILL.md`)**

```sh
/Applications/Flick.app/Contents/Helpers/flick skill generate --output "$HOME/.claude/skills/flick-cli/SKILL.md"
```

**检查连接 / Check the connection**

```sh
/Applications/Flick.app/Contents/Helpers/flick settings list --group ocr
```

返回 `IPC_UNAVAILABLE` 表示 Flick 没有运行，或访问开关没有开启。只有以你的 macOS 账户运行的程序能连接，不对网络开放。

`IPC_UNAVAILABLE` means Flick is not running or access is off. Only programs running under your macOS account can connect; nothing is opened to the network.
