# PolinniZhong/dsh-knit

⭐ 43 · JavaScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/PolinniZhong/dsh-knit) · [官网](https://www.npmjs.com/package/dsh-knit) · 个人维护 · 中文 README

**给 AI Coding Agent 的工作区上下文检索与生命周期追踪插件**

以 DSH 插件形式提供的任务感知工作区检索面板：递归扫描工作区内的 Markdown、代码与媒体文件，用本地 BM25+IDF 按当前会话内容排序，组织成主要/辅助/相关三层 Context Pack，并持续追踪每篇文档是否被读取、读后是否变更。默认词法模式纯本地字符串运算，不调模型、不联网；可选混合模式默认关闭，需自行配置 provider（Ollama/OpenAI 兼容），仅发送查询原话与候选文件标题摘要。代码档 v0.19 起支持 JS/TS/Python 等指定后缀，明确不支持 Go/Rust/Java 等语言。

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

- BM25+IDF 本地检索，按当前对话相关性排序，默认零模型调用、零网络
- 主要/辅助/相关三层 Context Pack，分层依据为确定性规则并给出可核验的理由行号
- 文档生命周期追踪：未读/已读/读后已更新/修改后重新读取
- 向 agent 提供 knit_docs 工具，返回三层任务上下文

## 适用场景

- Agent 长会话产出大量文档后，找回与当前任务最相关的文件
- 改代码前让 agent 通过 knit_docs 获取相关的源码与文档上下文
- 追踪哪些推荐文档已被读取、读后是否又被修改

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: > **面向 AI Coding Agent 的任务感知工作区上下文检索与生命周期追踪。**
> L11: **找到 → 组织 → 追踪**，默认的**词法模式**三步都在本机用字符串运算完成 —— 不调模型、不联网、零延迟、内容不出本机。
> L146: |**给 agent 用的 `knit_docs` 工具**：让模型拿回**三层任务上下文**（不是一条平铺列表）|✅|

## 星数曲线

```mermaid
xychart-beta
    title "PolinniZhong/dsh-knit 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-12-16", "2026-12-20", "2026-12-22"]
    y-axis "stars" 42 --> 50
    line [49, 44, 43, 43]
```

2026-11-23 49 → 2026-12-22 43（-6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `4bab081f311f` · [字段定义](../../DATASET.md)*
