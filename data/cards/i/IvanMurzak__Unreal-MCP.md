# IvanMurzak/Unreal-MCP

⭐ 73 · C++ · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/IvanMurzak/Unreal-MCP) · [官网](https://ai-game.dev) · 个人维护 · 中文 README

**把 Unreal 编辑器接入 MCP AI 代理的游戏开发工具**

由 C++ 编辑器插件、.NET sidecar（unreal-mcp-bridge）与 unreal-mcp-cli 组成，通过 MCP 协议把 Unreal Editor 连接给 AI 代理：代理可用自然语言生成/编译 C++、编辑 Blueprint、用 RQL 查询修改 actor 与资产、截屏自查、运行编辑器 Python、操作 Fab。支持云中继（ai-game.dev）或本地自托管 gamedev-mcp-server 两种模式，本地模式可离线运行并支持 token 认证。要求 Unreal Engine 5.5–5.9 Preview 与 C++ 项目，插件随项目编译；CLI 需 Node.js 22.14+。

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

- C++ 与 Blueprint 的生成、编辑、编译闭环，编译诊断带 file/line/severity 回传给代理
- RQL 数据层统一查询与修改 actor/资产/关卡，自有评测显示工具调用与 token 消耗更少
- 云（ai-game.dev）与本地自托管 gamedev-mcp-server 双模式，本地可离线与 air-gapped 运行
- 插件可从任意 plugin 扩展工具、prompts 与 resources，另支持运行时驱动游戏

## 适用场景

- 让 AI 代理在 Unreal 项目中生成类、修编译错误、搭关卡
- 用自然语言批量查询/修改场景资产并截屏验证
- 离线或内网环境下本地运行 MCP 服务器驱动编辑器

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L20: **Unreal MCP** (AI Game Developer for Unreal) connects any MCP-aware AI agent to the **Unreal Editor**. Ask in plai
> L22:  An AI agent talks MCP to the server; the server relays over SignalR to the unreal-mcp-bridge sidecar, which reache
> L26: **Status:** latest release (plugin, sidecar and CLI share one version) · Unreal Engine 5.5–5.9 Preview · sidecar bu

## 星数曲线

```mermaid
xychart-beta
    title "IvanMurzak/Unreal-MCP 星数(近 10 点)"
    x-axis ["2026-11-26", "2026-11-29", "2026-12-03", "2026-12-09", "2026-12-16", "2026-12-17", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 63 --> 74
    line [64, 65, 66, 67, 69, 70, 71, 72, 73, 73]
```

2026-11-26 64 → 2026-12-25 73（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `2932ce7bb5b0` · [字段定义](../../DATASET.md)*
