# DeepSeek Harness (dsh) 多模型配置教程

在线阅读：[https://codemeal.si/guides/deepseek-harness](https://codemeal.si/guides/deepseek-harness)

码粮 CodeMeal 支持一键安装 `@deepseek-ai/dsh` 并自动同步 `~/.dsh/profiles/{web,desktop,headless}`（及存在的 `acp`）下的 `cordis.patch.yml`，凭证文件 `~/.dsh/.credentials.yaml` 仅写入占位符 `PROXY_MANAGED`，全程通过进程级文件锁保护并发安全。
