# byjameson/atom-zero

⭐ 4 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/byjameson/atom-zero) · [官网](https://byjameson.github.io/atom-zero/) · 个人维护

**本地小模型个人助手：引用式文档问答加自验证编码循环**

一个正在构建中的本地 AI 系统，以 Python 包发布四个规模档位（63M/150M/300M/1.5B），用户通过 atomzero-quickstart 下载权重并启动本地浏览器聊天界面。功能覆盖带来源引用的文档问答（PDF/Markdown/HTML/DOCX 摄取）、任务管理、笔记、确定性算术/时间工具、预算与时间窗检查及记忆。研究侧提供沙盒化编码循环：提议补丁→跑测试→仅保留通过项并存为技能，人工审批合并。Apache-2.0、无遥测，1.5B 档需约 6 GB GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 四档模型（63M CPU demo 至 300M 三路路由档），全部 Apache-2.0 且无遥测
- 带来源与页码引用的本地 RAG 文档问答
- 沙盒编码循环：生成补丁、运行测试、通过才存为技能
- 确定性工具运行时：算术、任务、预算/时间窗检查

## 适用场景

- 在本地对个人文档做带出处的问答
- 离线环境下的单用户日常聊天与任务管理
- 观察小型模型自我改进循环的演示与研究

## 场景标签

`AI 助手` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L46: That downloads the 63M tiny tier, seeds a small demo corpus and opens a local
> L64: All are Apache-2.0, with no telemetry. Facts live in a local RAG index, not in
> L286: - **A source-cited RAG system** over your own text, Markdown, HTML, PDF and DOCX

## 星数曲线

```mermaid
xychart-beta
    title "byjameson/atom-zero 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-25"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 4, 4]
```

2026-12-03 3 → 2026-12-25 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `f2d84a962658` · [字段定义](../../DATASET.md)*
