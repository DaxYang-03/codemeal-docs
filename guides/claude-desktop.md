# Claude Desktop 本地网关接入教程

在线阅读：[https://codemeal.si/guides/claude-desktop](https://codemeal.si/guides/claude-desktop)

码粮 CodeMeal 自动识别 macOS（`~/Library/Application Support/Claude/`）与 Windows（Roaming `%APPDATA%\Claude\`、MSIX 商店版及 LocalAppData）的 Claude Desktop 配置目录，通过 3P Profile 将推理流量安全路由至 `http://127.0.0.1:15800/claude-desktop`，完整保留原有 `mcpServers` 配置。

开启总开关后，若检测到 Claude Desktop 正在运行，点击客户端卡片上的「重启生效」即可完成切换。
