# reichenbach/iwork_mcp

⭐ 50 · TypeScript · 推送 2026-11-18 · [GitHub](https://github.com/reichenbach/iwork_mcp) · 个人维护

**macOS 上让 AI 客户端自动化 iWork 的 MCP 服务器**

运行在 macOS 本机的 MCP 服务器，通过 stdio 或经 OAuth 2.1 保护的 Streamable HTTP 向客户端暴露 125 个工具，操作已安装的 Numbers、Pages 与 Keynote：创建与格式化文档、读写单元格、公式、图表、幻灯片布局，并导出为 PDF/CSV/EPUB/HTML 等格式。底层通过 JavaScript for Automation 调用 iWork 脚本接口，脚本调用带 30 秒/120 秒超时。需 macOS 13+、iWork 应用与 Node.js 18+，首次使用需系统授权 Automation 权限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 125 个工具覆盖 Numbers/Pages/Keynote 的创建、编辑、格式化与导出
- stdio 与 Streamable HTTP 双传输，共享同一工具集
- OAuth 2.1 动态客户端注册、PKCE S256 与轮换刷新令牌
- 一键命令为 Claude Desktop/Code、Codex 等客户端写入配置

## 适用场景

- 让 AI 助手在 Numbers 里搭建并更新预算表
- 通过对话生成带演讲者备注的 Keynote 演示文稿
- 让 agent 起草并导出格式化的 Pages 项目简报
- 在远程设备上经隧道安全访问家中 Mac 的 iWork 自动化

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: An agent-neutral MCP server for automating Numbers, Pages, and Keynote on macOS. It exposes 125 tools over local std
> L94: For local use, an MCP client communicates with the server over stdio. For remote use, the official SDK's Streamable

## 星数曲线

```mermaid
xychart-beta
    title "reichenbach/iwork_mcp 星数(近 14 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-27", "2026-11-29", "2026-12-01"]
    y-axis "stars" 37 --> 52
    line [40, 41, 38, 42, 43, 44, 45, 46, 47, 48, 50, 51, 50, 50]
```

2026-10-29 40 → 2026-12-01 50（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `fff8356a1b97` · [字段定义](../../DATASET.md)*
