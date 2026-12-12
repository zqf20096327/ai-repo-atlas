# kirkchinese/CiteCiter

⭐ 45 · JavaScript · MIT · 推送 2026-12-08 · [GitHub](https://github.com/kirkchinese/CiteCiter) · 个人维护 · 中文 README

**DSH 插件：从 Agent 真实工作中选中内容追问学习**

CiteCiter 是 DeepSeek Harness（DSH）的插件，面向想理解 Agent 工作过程的用户：在主对话、命令卡片或文档中选中一段，在保留来源、默认只读的独立 Topic 里追问，模型在小黑板上以 Markdown、公式、SVG、动画等方式讲解；支持教师模式在每轮结束后提醒知识点、可导出学习卡、文档/工作区文件带行号引用阅读。需 DSH 宿主和可用模型，通过 npm 包或 Git 发布标签安装；教师模式会产生额外的小模型请求，默认关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 选中对话/命令/文档片段，在保留来源的独立 Topic 中追问，不改动主对话
- 小黑板支持 Markdown、公式、表格、SVG 与隔离 HTML，可按关键帧/路径/公式做动画
- 教师模式用可选便宜模型逐轮判断值得理解的知识点，默认关闭
- 复用 DSH 的模型、工具、审批、权限、排队与插话机制

## 适用场景

- Agent 完成任务后，选中其回答或命令追问原理
- 导入 .md/.txt 文档或工作区文件，选中内容带行号引用提问
- 开启教师模式，在长任务中被提醒值得停下来理解的知识点
- 导出学习卡沉淀可回看的理解

## 场景标签

`AI 助手` `教程课程` · 领域:对话与助手

## 证据(README 行号)

> L11: CiteCiter 是 DeepSeek Harness（DSH） 的插件，帮你从 Agent 的真实工作中学习：选中对话、命令或文档里的一段，在保留来源的独立 Topic 里追问，用小黑板看懂关键关系，再回到原来的工作。主对话不
> L35: Citer 在右侧栏打开一个 Topic。它知道这段话出自哪个主对话，需要时自己去读来源，在小黑板上画图、推导或做动画，你可以一直追问。Topic 默认只读，追问不会写进主对话。
> L60: |**从理解继续动手** Act on what you understood|复用 DSH 的模型、工具、审批、权限、排队和插话；新 Topic 默认只读 DSH's models, tools, approvals, perm

## 星数曲线

```mermaid
xychart-beta
    title "kirkchinese/CiteCiter 星数(近 4 点)"
    x-axis ["2026-11-13", "2026-12-02", "2026-12-04", "2026-12-12"]
    y-axis "stars" 42 --> 46
    line [43, 44, 45, 45]
```

2026-11-13 43 → 2026-12-12 45（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `d78080419dc0` · [字段定义](../../DATASET.md)*
