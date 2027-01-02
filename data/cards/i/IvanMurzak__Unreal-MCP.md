# IvanMurzak/Unreal-MCP

⭐ 78 · C++ · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/IvanMurzak/Unreal-MCP) · [官网](https://ai-game.dev) · 个人维护

**将 Unreal Editor 接入 MCP AI agent 的 C++ 插件与 CLI 工具**

由 C++ 编辑器插件、.NET sidecar（unreal-mcp-bridge）和 npm CLI（unreal-mcp-cli）组成，通过 MCP 协议把 Unreal Editor 连接到 AI agent。agent 可生成/编译 C++ 与 Blueprint、用 RQL 语言查询和修改 actor/资产/关卡、截取视口截图自检、运行编辑器 Python、搜索并添加 Fab 内容。支持云（ai-game.dev）或本地（gamedev-mcp-server）两种连接模式。要求 UE 5.5–5.9 与 C++ 项目，支持 Windows/macOS/Linux x64，CLI 需 Node.js 22.14+。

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

- C++/Blueprint 的编写、编译与结构化错误回传，供 agent 自动修复
- RQL 数据层：一种语言查询和修改 actor、资产与关卡
- 视口/游戏视图/相机截图作为 agent 的视觉反馈
- 云（ai-game.dev）与本地自托管 MCP server 双模式

## 适用场景

- 用自然语言让 agent 在 Unreal 项目中生成类、编译并修错
- 批量查询和修改关卡中的 actor 与资产
- 离线/内网环境下本地运行 MCP server 驱动编辑器

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L20: **Unreal MCP** (AI Game Developer for Unreal) connects any MCP-aware AI agent to the **Unreal Editor**. Ask in plai
> L22:  An AI agent talks MCP to the server; the server relays over SignalR to the unreal-mcp-bridge sidecar, which reache
> L39: ✅ **Cloud or local** — `ai-game.dev` out of the box, or a self-hosted `gamedev-mcp-server`

## 星数曲线

```mermaid
xychart-beta
    title "IvanMurzak/Unreal-MCP 星数(近 11 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-16", "2026-12-17", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 65 --> 77
    line [66, 67, 69, 70, 71, 72, 73, 74, 75, 76, 76]
```

2026-12-04 66 → 2027-01-02 76（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `e7dbaa0b6a2d` · [字段定义](../../DATASET.md)*
