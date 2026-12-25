# grovegs/BehaviourTree

⭐ 37 · C# · MIT · 推送 2026-12-22 · [GitHub](https://github.com/grovegs/BehaviourTree) · 组织维护

**给 .NET/Unity/Godot 开发者的 C# 行为树框架**

Grove Games 开发的 C# 行为树框架，面向 .NET、Unity 与 Godot 三个平台。节点具备明确生命周期（Enter/Tick/Abort/Exit/Reset），通过类型化上下文传递状态，树以嵌套调用方式编写；Start/Tick/Stop 零分配，并自带独立时钟使冷却随树暂停。提供 [BehaviourNode] 特性生成构建器方法、Roslyn 分析器检查用法错误，Unity 侧含依赖注入、项目设置与可视化调试器，Godot 侧提供编辑器调试面板。安装走 NuGet 或 Unity Package Manager git URL。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 节点生命周期明确：进入必有一次 Exit，Abort 仅在中断时触发
- Start/Tick/Stop 零内存分配，支持 IL2CPP 与 NativeAOT
- [BehaviourNode] 特性自动生成构建器方法并解析服务
- Unity 可视化调试器与 Godot 编辑器调试面板

## 适用场景

- 为 Unity 游戏中的 NPC 编写决策逻辑
- 在 Godot 项目中构建可调试的行为树
- 在纯 .NET 服务端模拟 agent 行为

## 场景标签

 · 领域:游戏开发/AI 决策框架

## 证据(README 行号)

> L3: A behaviour tree framework for AI in C#, with **Unity** and **Godot** integrations. Nodes have a clear lifecycle and
> L18: - **Unity integration**: dependency injection, settings, a visual debugger and an on-device view.
> L19: - **Godot integration**: a debugger panel in the Godot editor.

## 星数曲线

```mermaid
xychart-beta
    title "grovegs/BehaviourTree 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-12-17", "2026-12-18", "2026-12-25"]
    y-axis "stars" 34 --> 38
    line [35, 36, 37, 37]
```

2026-11-26 35 → 2026-12-25 37（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `f22b01b1ad9f` · [字段定义](../../DATASET.md)*
