# EugenyN/BehaviorTrees

⭐ 83 · C# · MIT · 推送 2026-12-03 · [GitHub](https://github.com/EugenyN/BehaviorTrees) · 个人维护

**C# 行为树示例库，含 WinForms 可视化编辑器**

用于演示行为树（Behavior Trees）概念与工作原理的 C# 示例项目，面向游戏与机器人领域的 AI 行为建模。包含 BehaviorTrees 库（动作、条件、组合、装饰共 20 种节点，支持 JSON 序列化与自定义节点继承）、BehaviorTreesEditor 编辑器（树形列表编辑、保存、加载、运行树）、IronPython 脚本节点集成示例，以及 xUnit 单元测试。使用 net10.0 目标框架构建，需 .NET SDK，通过 dotnet 命令运行测试。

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

- 20 种内置节点（动作/条件/组合/装饰），可继承扩展自定义节点
- 树可序列化为 JSON，编辑器支持保存、加载与运行
- IronPython 脚本节点示例，支持语法高亮编辑与自定义 API 导入
- xUnit 单元测试覆盖树构建、组合、装饰、引擎与序列化

## 适用场景

- 为游戏 NPC 或机器人设计模块化的行为逻辑
- 学习行为树的概念与工作原理
- 基于示例扩展自己的脚本语言集成或节点类型

## 场景标签

`Agent 框架` `教程课程` · 领域:Agent 开发

## 证据(README 行号)

> L7: **Behavior Trees** (BT) is a simple, scalable, modular solution that represents complex AI behaviors and provides lo
> L19: * The project includes **BehaviorTrees** library with the main types of nodes: actions, conditions, composites and 
> L21: * **BehaviorTreesEditor** allows you to edit trees with a simple TreeList control, as well as to save, load and run


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `4f09a1abdc4b` · [字段定义](../../DATASET.md)*
