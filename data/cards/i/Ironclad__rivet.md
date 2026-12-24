# Ironclad/rivet

⭐ 4,749 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/Ironclad/rivet) · [官网](https://rivet.ironcladapp.com) · 组织维护

**可视化 AI Agent 与提示链构建 IDE 及 TypeScript 运行库**

包含两部分：Rivet 桌面应用（IDE）通过可视化图方式创建复杂 AI Agent 与提示链并嵌入应用；Rivet Core 是运行这些图的 TypeScript 库（NPM 包 @ironclad/rivet-core 与 @ironclad/rivet-node），可在用户应用中双向调用。内置 LLM、嵌入/向量数据库（Pinecone）与语音转文本（AssemblyAI）集成。提供 macOS/Linux/Windows 预编译安装包，也可从源码构建。README 声明项目已停止维护。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 可视化图方式创建 AI Agent 与提示链的桌面 IDE
- TypeScript 库（rivet-core/rivet-node）可将图嵌入自有应用
- 内置 OpenAI/Anthropic 模型、Pinecone 向量库与 AssemblyAI 语音转文本集成
- 提供三大平台预编译安装包

## 适用场景

- 用可视化方式搭建并调试多步骤提示链
- 把创建好的 Agent 图嵌入自己的 TypeScript 应用
- 为语音数据接入 LeMUR 框架处理流程

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L12:  Rivet, the IDE for creating complex AI agents and prompt chaining, and embedding it in your application.
> L32: Rivet is a desktop application for creating complex AI agents and prompt chaining, and embedding it in your applica
> L54: Rivet core is a TypeScript library for running graphs created in Rivet. It is used by the Rivet application, but ca

## 星数曲线

```mermaid
xychart-beta
    title "Ironclad/rivet 星数(近 17 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-15", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 4733 --> 4750
    line [4734, 4736, 4735, 4734, 4737, 4739, 4741, 4742, 4743, 4744, 4745, 4746, 4748, 4749, 4748, 4749, 4749]
```

2026-11-25 4,734 → 2026-12-24 4,749（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `c572556a39af` · [字段定义](../../DATASET.md)*
