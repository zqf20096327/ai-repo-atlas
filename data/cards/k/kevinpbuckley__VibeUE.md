# kevinpbuckley/VibeUE

⭐ 849 · C++ · MIT · 推送 2026-12-04 · [GitHub](https://github.com/kevinpbuckley/VibeUE) · [官网](https://www.vibeue.com) · 个人维护

**为 UE5.9 MCP 端点扩展编辑器 AI 工具集的插件**

VibeUE 是面向 Unreal Engine 5.9+ 的 MCP 扩展与 AI 编辑器工具集插件，接入引擎内置的 MCP server 与 ToolsetRegistry，补充引擎自有工具集未覆盖的领域：地形与真实地貌、音频、动画资产、Niagara 特效、UMG、高阶 Blueprint、StateTree 绑定、性能分析（.utrace 解析、独立进程采样）等，并提供 34 个 markdown 技能包。任何 MCP 兼容 agent（Claude Code、Cursor、Copilot 等）可经 Unreal 标准 MCP 端点驱动编辑器。前提是先启用 Unreal MCP 插件并启动服务器；需 Git，经脚本构建项目。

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

- 注册进引擎 ToolsetRegistry 的编辑器服务，可经 MCP 工具与 Python 双路径调用
- 地形工具从 GPS 坐标生成真实世界高度图与要素掩膜
- 性能分析：读取 .utrace 与日志生成性能摘要、独立进程采样、强制卡顿注入
- 34 个 markdown 技能包经 Unreal 原生 AgentSkill 系统发现与懒加载

## 适用场景

- 让 MCP agent 完成 Landscape 雕刻、植被与地形自动化编辑
- 用 agent 修复稀疏的 Behavior Tree/EQS 图或重命名黑板键
- 采集并分析 .utrace 里的掉帧、卡顿与线程/GPU 耗时分布
- 通过 agent 批量移动/重命名资产并回读校验结果

## 场景标签

 · 领域:游戏开发/AI 编辑器工具

## 证据(README 行号)

> L17: **VibeUE is the MCP Expansion + AI Editor Toolset for Unreal Engine 5.9+.** Unreal 5.8 added a
> L18: built-in MCP server and AI toolsets; VibeUE is an **MCP Expansion** that plugs straight into them and
> L23: Unreal's native `AgentSkill` system. Any MCP-capable agent (Claude Code, Cursor, Copilot, …) drives

## 星数曲线

```mermaid
xychart-beta
    title "kevinpbuckley/VibeUE 星数(近 19 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-07"]
    y-axis "stars" 781 --> 855
    line [787, 820, 825, 829, 831, 835, 837, 839, 841, 843, 842, 844, 845, 844, 845, 847, 849, 847, 849]
```

2026-11-07 787 → 2026-12-07 849（+62）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `2b2408803ac0` · [字段定义](../../DATASET.md)*
