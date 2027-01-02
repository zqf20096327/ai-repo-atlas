# kevinpbuckley/VibeUE

⭐ 877 · C++ · MIT · 推送 2026-12-25 · [GitHub](https://github.com/kevinpbuckley/VibeUE) · [官网](https://www.vibeue.com) · 个人维护

**给 UE5.9 开发者的 MCP 扩展编辑器工具集**

面向 Unreal Engine 5.9+ 的 MCP 扩展插件，接入引擎内置的 MCP 服务器与 ToolsetRegistry，为 MCP capable agent（如 Claude Code、Cursor）注册引擎自有工具集未覆盖的编辑器能力：地形与景观、植被、动画资产、Niagara、StateTree 绑定、性能分析、真实世界地形等，并通过 34 个 markdown skill 包供 agent 按需加载。依赖先启用引擎原生的 Unreal MCP 插件并启动服务器；免费 API key 仅解锁真实地形工具。安装方式为 git clone 到项目 Plugins 目录后用 PowerShell 脚本构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 作为 MCP 扩展直接接入 Unreal 5.9 原生 MCP 端点，无独立服务器
- 34 个 markdown skill 包经引擎 AgentSkill 系统被 agent 原生发现与懒加载
- 覆盖地形/植被/动画/Niagara/StateTree/性能分析等引擎工具集之外的领域
- 服务以 UToolsetDefinition 注册，工具方法可同时从 Python 以 unreal.*Service.* 调用

## 适用场景

- 让 AI agent 通过 MCP 驱动 UE 编辑器做地形与景观搭建
- 用 agent 批量执行资产移动、重命名并回读结果
- 在编辑器中做帧率分析与 .utrace 性能总结

## 场景标签

 · 领域:游戏开发/工具链

## 证据(README 行号)

> L17: **VibeUE is the MCP Expansion + AI Editor Toolset for Unreal Engine 5.9+.** Unreal 5.8 added a
> L23: Unreal's native `AgentSkill` system. Any MCP-capable agent (Claude Code, Cursor, Copilot, …) drives
> L151: ## 🚀 Installation & setup

## 星数曲线

```mermaid
xychart-beta
    title "kevinpbuckley/VibeUE 星数(近 20 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 844 --> 880
    line [849, 847, 849, 852, 853, 855, 858, 859, 862, 863, 864, 865, 866, 868, 869, 870, 873, 874, 877, 877]
```

2026-12-04 849 → 2027-01-02 877（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `3669bd3b08a4` · [字段定义](../../DATASET.md)*
