# Jgocunha/dynamic-neural-field-composer

⭐ 19 · C++ · MIT · 推送 2026-11-30 · [GitHub](https://github.com/Jgocunha/dynamic-neural-field-composer) · [官网](https://youtu.be/Ss_FOccIM_o) · 个人维护

**构建与仿真动态神经场（DNF）架构的 C++ 库与可视化应用**

提供 C++20 库和交互式应用两条使用路径：可通过 C++ 代码连接场、核、刺激与耦合元素组成 DNF 架构，也可用 ImGui 节点图编辑器在运行时实时调整；支持实时绘制场激活曲线、JSON 序列化保存/恢复仿真、以库形式嵌入其他 C++ 项目。元素套件覆盖 1D/2D 神经场、高斯/Mexican Hat 等核、刺激、噪声、耦合、记忆迹等。面向研究动态场理论、认知机器人与类工作记忆行为的科研与开发人员。提供 Windows/Linux/macOS 预编译二进制，也可经 vcpkg 从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 节点图编辑器在运行时连接与重配 DNF 元素
- 仿真架构可序列化为 JSON 并恢复
- 实时绘制场激活/输出/输入，提供 static 与 dynamic 两种启动器
- 元素套件含 1D/2D 场、核、刺激、噪声、耦合与 Hebbian 记忆迹

## 适用场景

- 构建工作记忆、胜者全取选择、序列生成等 DNF 仿真
- 在认知机器人研究中将 DNF 仿真嵌入 C++ 项目
- 通过可视化编辑器交互式调参并观察场动力学

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L23: This library lets you design, connect, simulate, and visualize DNF architectures at runtime, either programmaticall
> L26: - **Visual node-graph editor** — connect and reconfigure elements at runtime through an ImGui-based interface

## 星数曲线

```mermaid
xychart-beta
    title "Jgocunha/dynamic-neural-field-composer 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-11-23 19 → 2026-12-22 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `94d8c9956200` · [字段定义](../../DATASET.md)*
