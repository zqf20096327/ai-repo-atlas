# Galon-AI/galon-cli

⭐ 4 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/Galon-AI/galon-cli) · [官网](https://cloud.galon.ai/) · 组织维护

**面向开发者的 Galon 云命令行工具：部署站点与调用云 API**

Galon 云平台的 CLI 与 Python SDK，用于从终端把静态文件夹部署为私有预览、升级到生产环境、上传文件到 Galon Storage，并覆盖 compute/backend/functions/mail/geo/search/ai 等全部平台 API。支持浏览器一次性登录免复制密钥，SSH 场景提供 --no-browser 与 API key 方式；AI 助手可经 Galon MCP server 执行相同操作，敏感动作需人工审批。提供 PyPI、npm、Homebrew、winget 与独立二进制多渠道分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- pip/npm/Homebrew/winget 多渠道安装，含 x64/arm64/Apple silicon 独立二进制
- galon call 与 MCP 客户端执行相同 API 动作，付费/破坏性/生产动作需人工审批
- galon storage put 支持最大 5 GiB 分片上传、SHA-256 校验与断点续传
- galon link 将文件夹绑定到项目，人或 AI 在该目录操作指向正确项目

## 适用场景

- 从命令行把静态站点部署到 Galon 云的私有预览环境
- 在服务器或 CI 中用 API key 免浏览器登录执行部署
- 让 Claude/Cursor 等 MCP 客户端通过同一接口管理 Galon 云资源
- 上传大文件到 Galon Storage 并在中断后续传

## 场景标签

 · 领域:云平台/部署托管工具

## 证据(README 行号)

> L40: The CLI covers the whole Galon API, not only deploys. Each service has its own command group, with one subcommand p
> L51: `galon call <action>` runs the same actions an AI assistant runs through MCP, with the same permissions and the sam
> L69: The same actions are available to Claude, ChatGPT, Cursor, VS Code and other MCP clients through the Galon MCP serv

## 星数曲线

```mermaid
xychart-beta
    title "Galon-AI/galon-cli 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-22"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-14 4 → 2026-12-22 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `afb104c433ec` · [字段定义](../../DATASET.md)*
