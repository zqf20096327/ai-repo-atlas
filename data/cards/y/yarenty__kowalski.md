# yarenty/kowalski

⭐ 66 · Rust · MIT · 推送 2026-11-18 · [GitHub](https://github.com/yarenty/kowalski) · 个人维护

**本地小模型的任务流水线运行时：让 Ollama 模型自动完成日常整理**

单二进制的 Rust 应用，将小任务组成流水线（horde）：普通代码负责抓取、SQL 和文件写入，模型只负责写查询或段落，使 2B 模型在笔记本 CPU 上即可完成任务。内置晨报、文件夹监视、URL 摘要、知识编译等 horde，支持定时、文件触发和 webhook，输出为 Markdown 文件并可写入 Obsidian 库。接入 Ollama 或任意 OpenAI 兼容端点，支持 MCP 工具，状态持久化到 SQLite。危险步骤需用户批准，无遥测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制约 20 MB，无需 Docker 和数据库服务器
- 内置晨报/文件夹监视/URL 摘要/知识编译等 horde，支持定时与 webhook 触发
- 接入 Ollama 或任意 OpenAI 兼容端点，兼容 MCP 工具
- horde 以 Markdown 文件夹定义，可打包为 .kwf.zip 迁移

## 适用场景

- 让已在 Ollama 上运行的本地模型执行每天的页面整理
- 把投进 inbox 的文档自动总结成带截止日期的笔记
- 把文章、仓库和笔记编译成可提问的知识包

## 场景标签

`知识库管理` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: **You already have a local model. Kowalski gives it jobs.** A horde is a pipeline of small steps:
> L8: it at Ollama (or any OpenAI-compatible endpoint with your key) and give a horde your
> L113: One process holds the operator UI, the HTTP API, the horde runner and the agent core. Runs are

## 星数曲线

```mermaid
xychart-beta
    title "yarenty/kowalski 星数(近 2 点)"
    x-axis ["2026-10-28", "2026-11-30"]
    y-axis "stars" 65 --> 67
    line [66, 66]
```

2026-10-28 66 → 2026-11-30 66（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `f9ec7500344e` · [字段定义](../../DATASET.md)*
