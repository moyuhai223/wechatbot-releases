# WechatBot · Windows x64 依赖版

本仓库只提供更新说明和 Windows x64 框架依赖版下载，不存放项目源码。获取更新不需要登录 GitHub 或填写 API Key。

## 下载与安装

1. 打开 [正式版列表](https://github.com/moyuhai223/wechatbot-releases/releases)，选择版本号最高的正式版。若列表为空，说明首个公开版本尚未发布。
2. 下载 `WechatBot-WPF-版本号-win-x64-fdd.zip` 和同名 `.sha256` 文件。GitHub 自动生成的 Source code 压缩包不是程序。
3. 在 PowerShell 中执行 `Get-FileHash -Algorithm SHA256 -LiteralPath '下载文件的完整路径'`，与 `.sha256` 文件中的值对比。若不一致，请勿运行。
4. 安装 .NET 10 Desktop Runtime x64。退出旧程序并备份配置及数据库，解压到新的可写目录，按需迁移数据，再启动 `WechatBot.exe`。不要与自包含版混装。

## 后续更新

旧版用户首次切换到公开更新源需要手动升级一次。切换后，在「更新 → 查看依赖版更新」核对版本和 SHA-256，再确认「立即更新依赖版」。

请勿公开上传配置文件、密钥、聊天记录、日志或数据库。
