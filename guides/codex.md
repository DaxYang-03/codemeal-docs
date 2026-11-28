# OpenAI Codex CLI 一键配置指南（macOS / Windows）

在线阅读：[https://codemeal.si/guides/codex](https://codemeal.si/guides/codex)

码粮 CodeMeal 原生适配 macOS 与 Windows 版 OpenAI Codex CLI，自动无损修补 `~/.codex/config.toml` 并生成模型目录 `cc-switch-model-catalog.json`，从不接触或修改 `~/.codex/auth.json`。

## 快速步骤

1. 下载并登录 [码粮 CodeMeal 客户端](https://codemeal.si/download)。
2. 点击 Codex 卡片一键安装 `@openai/codex`（优先走国内镜像；Windows 自动写入用户级 `PATH` 并正确识别 `codex.cmd` / `codex.exe`）。
3. 打开总开关，在任意项目目录运行：

```sh
codex --version
codex exec --skip-git-repo-check "输出 OK 验证连通性"
```
