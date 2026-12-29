# kirkchinese/CiteCiter

⭐ 47 · JavaScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/kirkchinese/CiteCiter) · 个人维护 · 中文 README

**DSH 插件：选中 AI 工作片段，独立追问并理解**

CiteCiter 是 DeepSeek Harness（DSH）的插件，面向想让 Agent 完成任务后继续弄懂过程的用户。选中对话、命令或文档中的一段，在保留来源的独立 Topic 中追问；Topic 默认只读、不写回主对话，可在小黑板上以 Markdown、公式、SVG、动画等方式呈现讲解。支持教师模式（默认关闭，每轮判断一次并产生额外小请求）、可导出学习卡、文件阅读与行号引用，复用 DSH 的模型、权限与审批机制。需要 DSH 宿主与可用模型，版本须与宿主精确匹配。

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

- 选中主对话/文档选段，在保留来源的只读 Topic 中追问
- 小黑板支持 Markdown、公式、表格、SVG 与隔离 HTML 及动画
- 教师模式每轮判断知识点并提醒（默认关闭）
- 复用 DSH 的模型、工具、审批、权限与排队机制

## 适用场景

- Agent 完成任务后，选段追问弄懂实现思路
- 围绕工作区文件和文档提问并保留行号引用
- 导出学习卡留下可回看的理解

## 场景标签

`AI 助手` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L11: CiteCiter 是 DeepSeek Harness（DSH） 的插件，帮你从 Agent 的真实工作中学习：选中对话、命令或文档里的一段，在保留来源的独立 Topic 里追问，用小黑板看懂关键关系，再回到原来的工作。主对话不
> L60: |**看懂关系与过程** See relations and processes|小黑板支持 Markdown、公式、表格、SVG、图片和隔离 HTML；支持视觉的模型会查看渲染结果并自行修正；元素可以按关键帧、路径或公式动起来，
> L69: CiteCiter 需要 DSH 和一个可用的模型。用 `dsh --version` 查看宿主版本，再按下表安装对应的精确版本。以下示例以 DSH `0.3.0-rc.1` 为例。

## 星数曲线

```mermaid
xychart-beta
    title "kirkchinese/CiteCiter 星数(近 5 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-04", "2026-12-28", "2026-12-29"]
    y-axis "stars" 42 --> 48
    line [43, 44, 45, 47, 47]
```

2026-11-30 43 → 2026-12-29 47（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `3bb3f93ba665` · [字段定义](../../DATASET.md)*
