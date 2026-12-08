# dovvnloading/Graphlink

⭐ 38 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/dovvnloading/Graphlink) · 个人维护

**本地优先的画布式 AI 对话工作区：分支对话与可撤销 agent**

以图/画布形式组织 AI 对话的桌面应用：每个回复可作为节点分叉成多条独立对话线，各分支保留自己的历史，可将多条分支合并综合。节点支持网页研究、Python 运行、CSV 表格转图表与报告，多步工作交给带预算、可完全撤销的 agent。模型侧支持本地 Ollama/llama.cpp 与托管 API 端点，附带知识库导入与检索、Graph Runner 工作流与 MCP 工具连接。需 Python 3.12 与 Node.js 24 从源码安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对话按图分叉，分支可独立延续并综合（Synthesize Branches）
- 支持 Ollama、llama.cpp GGUF 与托管 API 端点，按任务选不同模型
- 节点可运行 Python、导入 CSV 并生成图表与报告
- Graph Runner 支持整图/选区运行、断点恢复与可复用工作流库

## 适用场景

- 事故排查时从一个问题分叉出多条调查线再综合结论
- 表格数据接入画布生成图表与报告并追踪版本
- 用本地模型在离线环境下进行分支式对话与研究

## 场景标签

`工作流自动化` `AI 助手` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: **A local-first desktop workspace for branching AI conversations.** Ask a question, fork a reply into two lines of i
> L51: |**Ollama** on your machine|Open **Settings → Ollama (Local)** to check server status or **Start Ollama** if it is 
> L69: 1. On an empty canvas choose **Write a message**. Ask *“Search got slower after a deploy. What should I check first

## 星数曲线

```mermaid
xychart-beta
    title "dovvnloading/Graphlink 星数(近 7 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-27", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-08"]
    y-axis "stars" 34 --> 39
    line [35, 36, 37, 36, 37, 38, 38]
```

2026-11-08 35 → 2026-12-08 38（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `3f1adc5a5ed0` · [字段定义](../../DATASET.md)*
