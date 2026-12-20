# kirkchinese/CiteCiter

⭐ 45 · JavaScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/kirkchinese/CiteCiter) · 个人维护 · 中文 README

**DSH 插件：选中 AI 工作内容在独立 Topic 追问学习**

CiteCiter 是 DeepSeek Harness（DSH）的插件，面向想弄懂 agent 工作过程的用户：在主对话的回答、命令、工具结果或文档中选中一段，在保留来源引用的独立 Topic 中追问，模型在小黑板上以 Markdown、公式、SVG 和动画讲解，Topic 默认只读且不写回主对话。功能包括教师模式（每轮结束后用便宜模型判断是否有值得学习的点）、可导出的学习卡、文件阅读与代码库变化感知，数据保存在来源会话目录中，支持按 DSH 版本对齐精确插件版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 选中对话、命令或文档片段，在带来源引用的独立 Topic 中追问
- 小黑板支持 Markdown、公式、表格、SVG 与隔离 HTML，视觉模型自查渲染结果
- 教师模式每轮结束后提示可学习的知识点（默认关闭）
- Topic 默认只读，复用 DSH 的模型、工具、审批与权限机制

## 适用场景

- agent 完成任务后，选中其回答或命令追问以理解原理
- 围绕工作区真实文件和文档选段提问，引用带行号可回原文
- 导出学习卡留档，记录从 AI 工作中学到的内容

## 场景标签

`AI 助手` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L11: CiteCiter 是 DeepSeek Harness（DSH） 的插件，帮你从 Agent 的真实工作中学习：选中对话、命令或文档里的一段，在保留来源的独立 Topic 里追问，用小黑板看懂关键关系，再回到原来的工作。主对话不
> L57: |**理解一段回答、代码、命令或工具结果** Understand an answer, code, a command or a tool result|带来源引用的独立 Topic，追问不会写入主对话 A separate T

## 星数曲线

```mermaid
xychart-beta
    title "kirkchinese/CiteCiter 星数(近 4 点)"
    x-axis ["2026-11-21", "2026-12-02", "2026-12-04", "2026-12-20"]
    y-axis "stars" 42 --> 46
    line [43, 44, 45, 45]
```

2026-11-21 43 → 2026-12-20 45（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `34eb4861c7c0` · [字段定义](../../DATASET.md)*
