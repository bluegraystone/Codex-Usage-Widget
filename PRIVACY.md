# 隐私说明 / Privacy Notice

## 中文

### 数据读取与可能的网络行为

小工具会在启动时及约每分钟启动一个短暂的本机 `codex.exe app-server --stdio` 进程，并通过本地标准输入/输出请求额度信息。该 Codex 进程可能使用既有的 Codex 登录状态访问 OpenAI 服务，因此本小工具不能被描述为完全离线或永不联网。

实时查询失败时，小工具可能检查以下回退来源：

- `%LOCALAPPDATA%\CodexUsageWidget\config.json`
- `%USERPROFILE%\.codex\sessions` 下近期 JSONL 文件的尾部，最多 12 个文件、每个文件最多 600 条尾部行或 2 MB
- 小工具自身上次成功的快照

session 行本身可能包含提示词和回复。小工具只提取额度字段，不会把对话正文写入自己的快照。小工具没有独立的广告、分析、遥测或向第三方上传日志的实现；它也不会直接打开、复制或保存 Codex 凭据文件，官方 Codex 进程使用现有配置和登录状态。只有在用户明确操作时，才会打开官方用量页面。

### 本地保存的位置

- `%LOCALAPPDATA%\UsageWidget\last-successful-snapshot.json`：额度、重置时间、Credits、数据来源和时间戳。
- `%LOCALAPPDATA%\UsageWidget\usage.log`：可能包含额度、数据来源、错误和本机路径；当前不会自动轮转或自动删除。
- `HKEY_CURRENT_USER\Software\UsageWidget`：界面设置。
- `HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Run\UsageWidget`：可选的随 Windows 启动值。

这些数据和设置会一直保留，直到您手动逐项删除。分享日志或截图前，请先检查并删除账户信息、用户名、本机路径、提示词、回复、令牌和其他私密内容。

---

## English

### Data access and possible network behavior

At startup and about once per minute, the widget launches a short-lived local `codex.exe app-server --stdio` process and requests usage data through local standard input/output. That Codex process may use the existing Codex sign-in state to access OpenAI services, so the widget must not be described as fully offline or never-networking.

If live lookup fails, the widget may inspect these fallback sources:

- `%LOCALAPPDATA%\CodexUsageWidget\config.json`
- Tails of recent JSONL files under `%USERPROFILE%\.codex\sessions`: up to 12 recent files and up to 600 tail lines or 2 MB per file
- The widget’s own last successful snapshot

Session lines can contain prompts and responses. The widget extracts quota fields only and does not write conversation bodies to its own snapshot. The widget has no independent ads, analytics, telemetry, or third-party log-upload implementation. It does not directly open, copy, or store Codex credential files; the official Codex process uses existing configuration and sign-in state. The official usage page opens only on explicit user action.

### Local storage locations

- `%LOCALAPPDATA%\UsageWidget\last-successful-snapshot.json`: usage, reset time, Credits, source, and timestamp.
- `%LOCALAPPDATA%\UsageWidget\usage.log`: may contain usage, data source, errors, and local paths; it does not currently rotate or auto-delete.
- `HKEY_CURRENT_USER\Software\UsageWidget`: interface settings.
- `HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Run\UsageWidget`: optional start-with-Windows value.

This data and these settings remain until you remove each item manually. Before sharing logs or screenshots, inspect and redact account data, usernames, local paths, prompts, responses, tokens, and other private material.
