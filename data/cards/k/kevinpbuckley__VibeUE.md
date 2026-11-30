# kevinpbuckley/VibeUE

⭐ 845 · C++ · MIT · 推送 2026-11-29 · [GitHub](https://github.com/kevinpbuckley/VibeUE) · [官网](https://www.vibeue.com) · 个人维护

**UE5.9 的 MCP 扩展与 AI 编辑器工具集**

面向 Unreal Engine 5.9+ 的插件，接入引擎内置 MCP 服务器并注册扩展工具集，覆盖地形/植被、音频、动画资产、Niagara 特效、UMG、高阶 Blueprint、StateTree 绑定与性能剖析等引擎自带工具集未覆盖的领域；提供 34 个 markdown 技能包，任何 MCP 兼容 agent（Claude Code、Cursor、Copilot 等）可通过引擎标准 MCP 端点驱动编辑器。需先启用 Unreal MCP 插件并启动服务器；通过 git clone 安装为项目插件并用构建脚本编译；真实地形工具需免费 API key。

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

- 扩展 UE 5.9 内置 MCP 端点，无需独立服务器
- 覆盖 landscape、foliage、动画、Niagara、StateTree 绑定、性能剖析等编辑器能力
- 34 个 markdown 技能包经引擎 AgentSkill 系统按需加载
- 工具同时注册为 BlueprintCallable，可从 Python 调用

## 适用场景

- 让 MCP agent 自动化编辑器中的地形与蓝图创作
- 读取 .utrace 并生成性能摘要、分析卡顿帧
- 通过 GPS 坐标生成真实世界地形高度图

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L17: **VibeUE is the MCP Expansion + AI Editor Toolset for Unreal Engine 5.9+.** Unreal 5.8 added a
> L23: Unreal's native `AgentSkill` system. Any MCP-capable agent (Claude Code, Cursor, Copilot, …) drives

## 星数曲线

```mermaid
xychart-beta
    title "kevinpbuckley/VibeUE 星数(近 21 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-27", "2026-11-30"]
    y-axis "stars" 782 --> 850
    line [789, 795, 797, 799, 800, 801, 787, 820, 825, 829, 831, 835, 837, 839, 841, 843, 842, 844, 845, 844, 845]
```

2026-10-28 789 → 2026-11-30 845（+56）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `83326df130e9` · [字段定义](../../DATASET.md)*
