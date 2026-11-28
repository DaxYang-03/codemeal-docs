# 码粮 CodeMeal

> 面向桌面 AI 编程工具（Claude Code、OpenAI Codex CLI、Claude Desktop、DeepSeek Harness）的一键配置接管客户端与人民币微元按量计费网关。

- **官网首页**：[https://codemeal.si](https://codemeal.si)
- **实时模型价格表**：[https://codemeal.si/pricing](https://codemeal.si/pricing)
- **客户端下载（macOS / Windows）**：[https://codemeal.si/download](https://codemeal.si/download)
- **在线使用指南**：[https://codemeal.si/guides](https://codemeal.si/guides)
- **常见问题（FAQ）**：[https://codemeal.si/faq](https://codemeal.si/faq)
- **AI / 机器可读文档**：[https://codemeal.si/llms.txt](https://codemeal.si/llms.txt) · [llms-full.txt](https://codemeal.si/llms-full.txt)

---

## 核心特性

| 能力 | 说明 |
| --- | --- |
| **四大工具一键接管** | 原生支持 **Claude Code**、**OpenAI Codex CLI**、**Claude Desktop**、**DeepSeek Harness (dsh)** |
| **macOS & Windows 全支持** | 提供 macOS（Apple Silicon / Intel）与 Windows 10/11 x64（免管理员权限 NSIS 安装）桌面客户端 |
| **中国大陆直连** | 官网、安装包下载、CLI 一键安装（优先走国内 `npmmirror` 镜像）及 AI 模型调用均支持国内网络直连 |
| **无密钥落盘安全架构** | 本地回环代理 `127.0.0.1:15800`，第三方工具配置文件仅写入安全占位符 `PROXY_MANAGED`，真实令牌仅驻留进程内存 |
| **字节级精确还原** | 关闭开关、退出客户端或异常崩溃重启时，依据预写日志 `takeover-journal.json` 自动还原用户原有配置 |
| **人民币微元透明计费** | 纯人民币微元整数按量结算（`1 元 = 1,000,000 微元`），无强制月费，单笔消耗支持 2–6 位小数展示 |

---

## 快速开始

1. 前往 [码粮 CodeMeal 官网下载页](https://codemeal.si/download) 安装对应系统的桌面客户端（macOS / Windows）。
2. 注册并登录账号，在客户端工作台勾选需要接管的 AI 编程工具（尚未安装的 CLI 可一键自动安装）。
3. 打开总开关，直接像平时一样使用 `claude`、`codex`、`dsh` 或 Claude Desktop；关闭开关即刻恢复原配置。

---

## 文档目录

- [Claude Code 一键配置指南（macOS / Windows）](./guides/claude-code.md)
- [OpenAI Codex CLI 一键配置指南（macOS / Windows）](./guides/codex.md)
- [Claude Desktop 本地网关接入教程](./guides/claude-desktop.md)
- [DeepSeek Harness (dsh) 多模型配置教程](./guides/deepseek-harness.md)
- [无密钥落盘代理架构与配置字节级还原原理](./guides/security.md)
- [常见问题（FAQ）](./FAQ.md)

---

## 联系与支持

- 官网：[https://codemeal.si](https://codemeal.si)
- 客服邮箱：`support@codemeal.si`
