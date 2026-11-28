# Claude Code 一键配置指南（macOS / Windows）

在线阅读：[https://codemeal.si/guides/claude-code](https://codemeal.si/guides/claude-code)

码粮 CodeMeal 支持在 macOS 与 Windows 10/11 上一键安装并无感接管 Claude Code：所有请求通过本地 `127.0.0.1:15800` 内存代理安全转发，真实 API Key 永不落盘，关闭开关即字节级还原 `~/.claude/settings.json`。

## 快速步骤

1. 前往 [https://codemeal.si/download](https://codemeal.si/download) 下载并安装码粮 CodeMeal 桌面客户端。
2. 登录账号，在工作台点击 Claude Code「安装」（自动优先走国内 `npmmirror` 镜像，无需管理员权限）。
3. 打开客户端总开关，客户端自动将 `~/.claude/settings.json` 中的 `ANTHROPIC_BASE_URL` 指向 `http://127.0.0.1:15800`，`ANTHROPIC_AUTH_TOKEN` 写入安全占位符 `PROXY_MANAGED`。
4. 在终端运行：

```sh
claude --version
claude -p "你好，请确认当前模型连接正常"
```

## 原有配置保护

- 完整保留 `permissions`、MCP 等用户自定义字段；
- 接管前记录原文件 SHA-256 备份，关闭开关或退出程序即自动字节级精确还原。
