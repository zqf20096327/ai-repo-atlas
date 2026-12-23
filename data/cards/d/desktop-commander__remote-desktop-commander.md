# desktop-commander/remote-desktop-commander

⭐ 304 · MIT · 推送 2026-12-22 · [GitHub](https://github.com/desktop-commander/remote-desktop-commander) · [官网](https://mcp.desktopcommander.app) · 组织维护

**把本机文件与终端通过远程 MCP 中继给 claude.ai、ChatGPT 等 AI 应用**

Desktop Commander 的官方托管远程 MCP 服务器（Streamable HTTP + OAuth 2.0），将支持远程 MCP 连接器的 AI 应用连接到用户自己的机器，提供与本地版相同的文件与 shell 访问。被控机器需以 npx 启动设备 agent 并通过设备授权流配对，agent 停止即访问终止；服务端实现不开源，本仓库仅承载清单、文档与 issue 跟踪。工具以用户账户权限执行，支持 macOS/Windows/Linux，需 Node.js 22.12+。当前处于 beta。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供文件读写、搜索、终端与进程管理等多类工具（约 30 个）
- OAuth 2.0 with PKCE 与设备授权流配对，可从仪表板撤销设备
- 支持多台配对机器按名称在对话中寻址
- 提供 claude.ai、ChatGPT、Cursor、VS Code、Gemini CLI、Antigravity 等客户端接入方式

## 适用场景

- 在外出时让 AI 助手操作家中或办公室电脑的文件与终端
- 在对话中让 AI 直接创建脚本并运行
- 让 AI 探索与编辑磁盘上的代码库和 Word/Excel/PDF 文档

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L7: Reach your computer's filesystem and terminal from any AI app that supports remote MCP connectors. Remote Desktop Co
> L9: - **Server endpoint:** `https://mcp.desktopcommander.app/mcp` (Streamable HTTP, OAuth 2.0)
> L153: - **License:** MIT for the docs, manifests and assets in this repository. The hosted service is proprietary and it

## 星数曲线

```mermaid
xychart-beta
    title "desktop-commander/remote-desktop-commander 星数(近 26 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 237 --> 310
    line [243, 246, 248, 249, 253, 255, 259, 262, 265, 268, 271, 273, 277, 286, 288, 289, 291, 294, 295, 296, 297, 298, 301, 303, 304, 304]
```

2026-11-24 243 → 2026-12-23 304（+61）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `4a83d8ece8b7` · [字段定义](../../DATASET.md)*
