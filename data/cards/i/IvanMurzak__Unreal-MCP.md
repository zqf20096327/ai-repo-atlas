# IvanMurzak/Unreal-MCP

⭐ 65 · C++ · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/IvanMurzak/Unreal-MCP) · [官网](https://ai-game.dev) · 个人维护

**将 Unreal 编辑器接入 MCP AI agent 的插件与 CLI**

由 C++ 编辑器插件、.NET sidecar（unreal-mcp-bridge）和 Node.js CLI 组成的 MCP 接入层，把 Unreal Editor（5.5–5.8）连接到任意 MCP 兼容的 AI agent。agent 可通过 RQL 数据层增删 actor/资产/关卡、生成并编译 Blueprint 与 C++、运行编辑器 Python、截图验证结果、搜索并添加 Fab 内容。连接走 ai-game.dev 云中继（默认）或本地自托管 gamedev-mcp-server，本地模式无账号、流量留在 localhost，支持 token 认证。面向使用 Unreal 的游戏开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- RQL 数据层用统一语言查询与修改 actor、资产、关卡
- C++/Blueprint 编写-编译-回传结构化错误的闭环
- 云端（ai-game.dev）与本地 gamedev-mcp-server 两种连接模式
- unreal-mcp-cli 可为 Claude Code、Cursor 等 agent 写入 MCP 配置

## 适用场景

- 用自然语言让 agent 在 Unreal 项目中放置 actor、改关卡、截图自检
- 让 agent 生成并编译 Blueprint/C++ 类并自动修复编译错误
- 离线或内网环境下通过本地 MCP server 驱动编辑器
- 批量资产操作（如用 Python 脚本批量重命名）交给 agent 执行

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L20: **Unreal MCP** (AI Game Developer for Unreal) connects any MCP-aware AI agent to the **Unreal Editor**. Ask in plai
> L22:  An AI agent talks MCP to the server; the server relays over SignalR to the unreal-mcp-bridge sidecar, which reache
> L39: ✅ **Cloud or local** — `ai-game.dev` out of the box, or a self-hosted `gamedev-mcp-server`

## 星数曲线

```mermaid
xychart-beta
    title "IvanMurzak/Unreal-MCP 星数(近 12 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-16", "2026-11-18", "2026-11-21", "2026-11-29", "2026-11-30"]
    y-axis "stars" 50 --> 66
    line [51, 52, 54, 51, 57, 58, 60, 61, 63, 64, 65, 65]
```

2026-10-28 51 → 2026-11-30 65（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `6515d615f1b6` · [字段定义](../../DATASET.md)*
