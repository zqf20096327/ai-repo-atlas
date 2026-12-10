# PolinniZhong/dsh-knit

⭐ 49 · JavaScript · MIT · 推送 2026-11-20 · [GitHub](https://github.com/PolinniZhong/dsh-knit) · [官网](https://www.npmjs.com/package/dsh-knit) · 个人维护 · 中文 README

**给 AI 编码 Agent 用的本地任务上下文检索与追踪插件**

DSH 的一个插件，扫描整个工作区的文档、代码与媒体，按当前对话任务用 BM25+IDF 本地排序，组织成主要/辅助/相关三层 Context Pack，并追踪每篇上下文是否被读取、读后是否变更。默认词法模式纯本地字符串运算，不调模型、不联网；可选混合模式默认关闭，需自行配置 provider。面向使用 AI 编码 Agent 的开发者，通过 dsh plugin 命令安装，面板每 5 秒轮询刷新，并给 agent 提供 knit_docs 工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按当前任务三层组织上下文（主要/辅助/相关），每条给出可核验的命中理由
- 文档生命周期追踪：未读/已读/读后已更新等状态
- 默认词法模式零模型调用、零网络、内容不出本机
- 向代码/文档/媒体三类文件提供同一套检索与追踪链路

## 适用场景

- AI Agent 一轮对话产出大量文档后找回当前任务相关的那几篇
- 让 agent 通过 knit_docs 拿到三层任务上下文而非平铺文件列表
- 追踪 agent 读过哪些工作区文件、读后文件是否被改动

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: > **面向 AI Coding Agent 的任务感知工作区上下文检索与生命周期追踪。**
> L11: **找到 → 组织 → 追踪**，默认的**词法模式**三步都在本机用字符串运算完成 —— 不调模型、不联网、零延迟、内容不出本机。
> L146: |**给 agent 用的 `knit_docs` 工具**：让模型拿回**三层任务上下文**（不是一条平铺列表）|✅|

## 星数曲线

```mermaid
xychart-beta
    title "PolinniZhong/dsh-knit 星数(近 2 点)"
    x-axis ["2026-11-11", "2026-12-10"]
    y-axis "stars" 48 --> 50
    line [49, 49]
```

2026-11-11 49 → 2026-12-10 49（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `2d16609316bf` · [字段定义](../../DATASET.md)*
