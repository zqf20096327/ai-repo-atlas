# AhmedGD1/takobi_ai

⭐ 21 · C# · MIT · 推送 2026-12-16 · [GitHub](https://github.com/AhmedGD1/takobi_ai) · 个人维护

**Godot 4 C# 行为树与状态机游戏 AI 框架**

面向 Godot 4.8+/.NET 的 C# 行为树库，同时内置独立可用的通用有限状态机 TakobiFSM。提供可停靠的实时调试面板（可视化 tick 状态与节点状态）、Godot Monitors 内建性能剖析、自定义检查器编辑器、$key 前缀的 Blackboard 绑定、SubTree 子树复用与循环引用保护、零分配 tick 路径等机制。节点库含响应式/随机组合节点与多种装饰器。通过下载 Release 解压到 addons 目录安装，需 Godot 4.8+（.NET 版）与 .NET SDK 10。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 EditorDebuggerPlugin 的实时调试面板，可视化 tick 与节点状态
- 零分配 tick 路径，参数解析预先缓存
- 代码优先的泛型 FSM（TakobiFSM），可独立使用或与行为树配合
- 支持 $key Blackboard 绑定与 SubTree 复用

## 适用场景

- 为 Godot 游戏中的 NPC 编写行为树决策逻辑
- 用 FSM 管理角色状态转换（Idle/Run/Attack 等）
- 运行时实时调试游戏 AI 树的执行状态

## 场景标签

 · 领域:游戏开发/AI 框架

## 证据(README 行号)

> L3: A behavior tree library for **Godot 4.8+ / C# (.NET 10)**, built on native Godot editor APIs
> L22: - **Finite State Machine (`TakobiFSM`)** — a lightweight, code-first, generic FSM with a fluent state/transition AP

## 星数曲线

```mermaid
xychart-beta
    title "AhmedGD1/takobi_ai 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 11 --> 22
    line [12, 17, 18, 19, 20, 21, 21]
```

2026-12-04 12 → 2027-01-02 21（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `e4c4e1ac7505` · [字段定义](../../DATASET.md)*
