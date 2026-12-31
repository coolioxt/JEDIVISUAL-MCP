# JEDIVISUAL MCP

JEDIVISUAL 的 Photoshop 本地 MCP 连接器。这个仓库发布经签名验证的版本清单和安装包，供插件按需下载。

**当前版本 2.0.11**　·　[查看发布版本](https://github.com/coolioxt/JEDIVISUAL-MCP/releases/latest)　·　[离线下载](https://github.com/coolioxt/JEDIVISUAL-MCP/releases/download/v2.0.11/JEDIVISUAL-Local-2.0.11.mcpb)

## 2.0.11 更新内容

- 同步 JEDIVISUAL 2.0.30 的工具定义。客户端先于 Photoshop 面板启动时，也能识别 Magnific Retouch 的蒙版参数、扩图选项、提示词模型和直传自检。连接后以当前面板提供的工具为准。
- 使用新版面板时，先用 `list_models` 查看供应商和参数。共享模型用 `options.provider=magnific`，蒙版精修用 `masked_edit` 的 `provider=magnific`。生成任务用原任务号查询 `generation_status`。智能分层返回 `project_warning` 时，请核对 Magnific 项目，不要重复生成。
- 面板 2.0.30 支持在「设置 → API 密钥 → Magnific → 结果保存到」选择项目或文件夹。输入素材与结果使用同一位置，共享成员可能有权查看。账号授权和上传由 Photoshop 面板处理。连接器保留 43 项基础工具和 122 项可选扩展，兼容 2.0.16 及以上的 2.0 系列面板。

## 在 Photoshop 中使用

1. 安装 JEDIVISUAL 2.0.16 或兼容的新版本，完成插件激活。
2. 进入「设置 → MCP」，选择 Claude Desktop、Codex、Antigravity 或 WorkBuddy。点击安装或配置，按客户端提示确认。
3. 重启对应客户端，打开 JEDIVISUAL 面板并开启「连接」。用 `get_document` 读取一张测试图的尺寸来检查连接。

Claude Desktop 使用 MCPB。其余客户端需要 Node.js 18 或更高版本，建议安装 [Node.js 官方 LTS](https://nodejs.org/en/download)。Mac 上自动配置 Codex 还需 Codex CLI。Windows 可复制面板显示的配置到客户端。

## 分发与更新

- [channel.json](./channel.json) 列出版本、兼容面板版本、包大小、SHA-256 摘要和 Ed25519 签名。面板包含验证公钥。离线文件与在线包使用相同的验证规则。
- 需要离线安装时，先将对应版本的 `.mcpb` 和 `channel.json` 保存到同一文件夹，在面板选择「导入离线包」。[dist](./dist) 保存相同的版本文件。
- 更新时保留已有可用版本。需要更新的客户端可单独配置，日常连接无需访问 GitHub。
- 在本机运行的连接器通过标准输入输出与客户端通信，通过本机回环地址连接 Photoshop。GitHub 仅提供版本和安装文件。智能体及所选云端模型的数据处理取决于对应服务与操作。
- 只连接信任的客户端。连接的智能体可读取和修改当前 Photoshop 文档。可关闭扩展工具。运行自定义脚本前会请求单独确认。

## Third-party notices

The MCPB contains the license notices for Francis Anderson's Photoshop integration and Zod in `server/LICENSE.francisanderson` and `server/vendor/LICENSE`.
