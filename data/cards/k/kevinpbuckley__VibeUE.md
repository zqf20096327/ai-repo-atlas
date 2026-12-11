# kevinpbuckley/VibeUE

⭐ 852 · C++ · MIT · 推送 2026-12-09 · [GitHub](https://github.com/kevinpbuckley/VibeUE) · [官网](https://www.vibeue.com) · 个人维护

**为 Unreal Engine 5.9 MCP 扩充编辑器 AI 工具集的插件**

VibeUE 是接入 Unreal Engine 5.9 内置 MCP 服务器与 AI 工具集的扩展插件：以 ToolsetRegistry 注册服务，使方法成为 MCP 端点上可调用的工具，并提供 34 个 markdown 技能包。覆盖地形/植被、音频、动画资产、Niagara、UMG、StateTree 绑定、性能分析等引擎自带工具集未覆盖的领域。安装需先启用引擎原生 Unreal MCP 插件并启动服务器，再以 git clone 方式放入项目 Plugins 目录并用构建脚本编译运行。任何支持 MCP 的 agent（Claude Code、Cursor、Copilot 等）可通过引擎标准 MCP 端点驱动编辑器。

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

- 作为 UE 5.9 原生 MCP 的扩展插件，无独立服务器
- 服务注册进 ToolsetRegistry，方法同时可从 Python 调用
- 34 个 markdown 技能包经引擎 AgentSkill 系统原生发现
- 覆盖地形/植被、动画、Niagara、StateTree 绑定与性能分析等工具

## 适用场景

- 让 MCP agent 通过对话操作 Unreal 编辑器完成地形与蓝图编辑
- 用 AI 工具读取 .utrace 与日志生成性能摘要
- 从 GPS 坐标生成真实世界地形高度图与要素掩膜

## 场景标签

 · 领域:游戏开发工具

## 证据(README 行号)

> L17: **VibeUE is the MCP Expansion + AI Editor Toolset for Unreal Engine 5.9+.** Unreal 5.8 added a
> L23: Unreal's native `AgentSkill` system. Any MCP-capable agent (Claude Code, Cursor, Copilot, …) drives
> L124: 1. **Toolsets** (`ToolsetRegistry`) — VibeUE's services register as `UToolsetDefinition`s, so their

## 星数曲线

```mermaid
xychart-beta
    title "kevinpbuckley/VibeUE 星数(近 17 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-11"]
    y-axis "stars" 829 --> 854
    line [831, 835, 837, 839, 841, 843, 842, 844, 845, 844, 845, 847, 849, 847, 849, 852, 852]
```

2026-11-12 831 → 2026-12-11 852（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `0db5a1797c9b` · [字段定义](../../DATASET.md)*
