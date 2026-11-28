# 无密钥落盘代理架构与配置字节级还原原理

在线阅读：[https://codemeal.si/guides/security](https://codemeal.si/guides/security)

## 1. 无密钥落盘本地代理

- 本地代理严格绑定 `127.0.0.1:15800` 回环地址，不向局域网或公网暴露。
- 写入 Claude Code、Codex、DSH 配置文件的只有占位符 `PROXY_MANAGED`，真实转发凭证仅保存在客户端运行内存中。
- 本地状态文件（`session.json`、`takeover-journal.json`）严禁持久化任何 `sk-` 转发密钥。

## 2. 预写日志与字节级还原

- 接管前先计算原文件 SHA-256 并写入私有备份与预写日志；
- 正常退出、关闭开关或异常崩溃重启时，若文件未被外部改动则 100% 字节级还原；若用户曾在接管期间修改过其他字段，则执行字段级无损合并。
