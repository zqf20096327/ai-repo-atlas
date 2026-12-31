# sutaniese/vesper-mcp

⭐ 5 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/sutaniese/vesper-mcp) · [官网](https://getvesper.dev) · 个人维护

**给 AI 编码 agent 提供数据集搜索/下载/清洗/划分的 MCP server**

本地优先的 Model Context Protocol 服务器，让 Codex、Cursor、Claude、VS Code、Gemini CLI 等编码 agent 通过调用 8 个结构化工具来查找、检查、下载、分析、清洗和划分数据集，替代逐次生成一次性 pandas/Polars 脚本。覆盖 Hugging Face、Kaggle、OpenML、Zenodo 等数据源；公开源无需账号或 API key，可选 key 用于提高限额或解锁更多源。提供带种子、分层、组感知的划分与重叠校验，npx 一键安装并自动写入 agent 配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 个类型化工具覆盖搜索/检查/下载/分析/清洗/划分全流程
- 种子化、分层、组感知的数据划分并做重叠校验
- 公开数据源免账号免 API key 开箱可用，可选 key 存于系统钥匙串
- npx 安装器自动配置多个编码 agent 并备份既有配置

## 适用场景

- 让编码 agent 直接查找并拉取 Hugging Face/Kaggle 数据集
- 在训练前做缺失值、重复、类别平衡等数据体检
- 生成可复现的 train/val/test 划分与 manifest

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: **Local-first dataset tools for AI coding agents.** Vesper is a Model Context Protocol (MCP) server that lets Codex,
> L18: The setup installs the pinned server version, creates a managed Python environment (uv if available, otherwise venv

## 星数曲线

```mermaid
xychart-beta
    title "sutaniese/vesper-mcp 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-30 5 → 2026-12-31 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `6722390c36ba` · [字段定义](../../DATASET.md)*
