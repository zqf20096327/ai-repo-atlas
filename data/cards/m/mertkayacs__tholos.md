# mertkayacs/tholos

⭐ 19 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/mertkayacs/tholos) · [官网](https://tholos.mertkayacs.com) · 组织维护

**本地 AI 助手共享工作区：定时任务、共享表格与逐操作审批**

Tholos 是运行在本地的一个 Python 进程加 SQLite 数据库的应用，多个小型 AI 助手（agent）各带角色、模型与工具列表，按时间表执行任务，共同填写共享表格、Markdown 笔记与任务看板。核心机制包括：每次模型输出为经 JSON schema 校验的单步操作；对工具调用执行 allow/ask/deny 规则并逐参数审批（可在浏览器或 Telegram 中答复）；每次编辑记录作者与版本。自带 1.56 GB 的 Tholos-2B 模型可在 CPU 运行，应用、权重、基准与训练代码均为 Apache-2.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个 agent 可配置角色、模型、工具与定时计划（最短 5 分钟间隔）
- 工具调用按 allow/ask/deny 规则审批，审批精确到参数，支持 Telegram 答复
- 共享表格/笔记带作者与版本记录，替换前须读取最新版本
- Tholos-2B 模型（1.56 GB）在 CPU 上经 llama.cpp 运行

## 适用场景

- 让 Scout/Analyst/Writer 团队定时抓取论文并生成周报
- 监控商品页面价格，达到目标价时给我派任务
- 在本地隔离环境中让 agent 整理表格与笔记，敏感操作先经我批准

## 场景标签

`AI 助手` `知识库管理` · 领域:对话与助手

## 证据(README 行号)

> L34: Tholos is a free, open-source workspace where small AI assistants (agents) work on your own computer. Each assistan
> L47: |**Your rules**|Every tool call is checked against allow, ask or deny rules for an agent, a tool and a target such 
> L120: You need Python 3.11 or newer, uv and a model server. For the default Tholos-2B model, install Ollama first, then 

## 星数曲线

```mermaid
xychart-beta
    title "mertkayacs/tholos 星数(近 3 点)"
    x-axis ["2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 10 --> 20
    line [11, 19, 19]
```

2026-12-28 11 → 2027-01-02 19（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `cde92a2e763c` · [字段定义](../../DATASET.md)*
