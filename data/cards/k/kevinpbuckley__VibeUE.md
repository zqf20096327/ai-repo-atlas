# kevinpbuckley/VibeUE

⭐ 855 · C++ · MIT · 推送 2026-12-10 · [GitHub](https://github.com/kevinpbuckley/VibeUE) · [官网](https://www.vibeue.com) · 个人维护

**UE5.9 编辑器的 MCP 扩展与 AI 工具集，供 agent 驱动编辑器**

面向 Unreal Engine 5.9+ 的 MCP 扩展插件：接入引擎自带的 MCP 服务器与 ToolsetRegistry，注册地形、植被、音频、动画资产、Niagara、StateTree 绑定、性能分析等引擎自带工具集未覆盖的编辑器能力，并通过引擎的 AgentSkill 系统提供 34 个 markdown 技能包。任何支持 MCP 的 agent（Claude Code、Cursor、Copilot 等）可经标准 MCP 端点调用这些工具。需先启用引擎原生 Unreal MCP 插件；服务方法亦可从 Python 以 unreal.*Service 调用。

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

- 以 UToolsetDefinition 注册工具，方法同时可通过 MCP 与 Python（unreal.*Service）调用
- 覆盖引擎自带工具集之外的地形、植被、Niagara、StateTree 绑定、性能分析等领域
- 经 AgentSkill 系统提供 34 个 markdown 技能包，由 ListSkills/GetSkills 按需加载
- terrain_data 等两个工具直接注册在 MCP 端点；真实地形工具需免费 API key

## 适用场景

- 让 Claude Code 或 Cursor 通过 MCP 端点编辑 Landscape、Foliage、Niagara 等编辑器资产
- 用 agent 读取 .utrace 与日志生成性能摘要
- 在无人工值守场景下运行独立进程的性能采样

## 场景标签

 · 领域:游戏开发/AI 辅助编辑器工具

## 证据(README 行号)

> L17: **VibeUE is the MCP Expansion + AI Editor Toolset for Unreal Engine 5.9+.** Unreal 5.8 added a
> L23: Unreal's native `AgentSkill` system. Any MCP-capable agent (Claude Code, Cursor, Copilot, …) drives
> L127: 1. **Toolsets** (`ToolsetRegistry`) — VibeUE's services register as `UToolsetDefinition`s, so their

## 星数曲线

```mermaid
xychart-beta
    title "kevinpbuckley/VibeUE 星数(近 17 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 833 --> 857
    line [835, 837, 839, 841, 843, 842, 844, 845, 844, 845, 847, 849, 847, 849, 852, 853, 855]
```

2026-11-14 835 → 2026-12-13 855（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `cfbc6bd8e3f0` · [字段定义](../../DATASET.md)*
