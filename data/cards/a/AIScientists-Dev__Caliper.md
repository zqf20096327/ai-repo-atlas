# AIScientists-Dev/Caliper

⭐ 199 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/AIScientists-Dev/Caliper) · [官网](https://caliper.morphmind.ai/open/) · 组织维护 · 中文 README

**为编程 AI agent 提供监督分级：告诉你哪些任务需要人工检查**

Caliper 本身不是 agent，而是安装在本地、旁路读取 Claude Code 与 Codex 日志的监督层：用户设定介入比例（如每 10 个任务检查 1 个），Caliper 挑出最可能出错的任务展示，并统计放行任务的错误率；发布等风险操作始终提示用户。核心基于 Python 标准库的规则与统计（逻辑回归分数、自适应 conformal 控制），无云端、无 API key；可选接 Ollama 本地模型提升阶段命名与判定清晰度。当前为研究预览版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 一个转盘设定介入频率，从每个任务到 1/20
- 本地读取 agent 日志，只读不写入，不发送数据到云端
- 放行任务的实测错误率统计展示
- 附 RNA-seq、生物统计等分析 pack 与三个基准的可复现脚本

## 适用场景

- 每天跑 Claude Code/Codex 数小时，减少逐个检查的时间
- 在私有数据上跑本地模型并保留人工检查记录
- 了解 agent 自主运行时的实际出错频率

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L20: Caliper is not an agent. It sits beside the coding agents you already use, reads their logs on
> L31: |A layer beside your agents that watches their jobs, read-only|Not an agent. It writes no code, runs no commands an
> L59: agents (Caliper reads their own log files). The core is rules and statistics on the Python

## 星数曲线

```mermaid
xychart-beta
    title "AIScientists-Dev/Caliper 星数(近 3 点)"
    x-axis ["2026-12-19", "2026-12-23", "2026-12-25"]
    y-axis "stars" 197 --> 200
    line [198, 199, 199]
```

2026-12-19 198 → 2026-12-25 199（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `4474ce017611` · [字段定义](../../DATASET.md)*
