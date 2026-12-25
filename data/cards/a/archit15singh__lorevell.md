# archit15singh/lorevell

⭐ 25 · Rust · MIT · 推送 2026-11-26 · [GitHub](https://github.com/archit15singh/lorevell) · [官网](https://archit15singh.github.io/posts/2026-02-28-designing-cli-tools-for-ai-agents/) · 个人维护

**本地 Markdown 知识库，为人和编码 Agent 提供检索与记忆**

以纯 Markdown 文件为知识源、SQLite 为可弃用索引的本地知识管理工具：提供 CLI 命令增删改查笔记、wiki 链接与反向链接解析、关键词/混合（含本地 embedding AllMiniLM-L6-V2）检索，以及绑定 127.0.0.1 的本地浏览器界面。通过 setup 命令向 Claude Code 或 Codex 安装技能，让 Agent 在项目内检索并沉淀经验；dream 子命令调用既有 headless Agent 批量整理笔记并以 git 快照与检索指标门控提交。不含推理模型，由外部 Agent 提供推理能力。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Markdown 为源、SQLite 为一次性索引，vault 由专用 Git 仓库管理
- 关键词为默认离线检索，Hybrid 模式加入本地语义检索（AllMiniLM-L6-V2）
- setup --agent claude/codex 将检索与整理技能装入既有 Agent 项目
- dream 整理带 git 快照、batch 校验与可选 --eval-set 检索指标门控

## 适用场景

- 让编码 Agent 在写代码前先检索已沉淀的过程笔记
- 把个人或团队的可复用经验存为可携带的 Markdown 文件
- 在浏览器中浏览、搜索并复用带链接上下文的历史笔记

## 场景标签

`知识库管理` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L7: For Lorevell-owned vaults, Markdown is the source of truth. Read-only external recall keeps its configured source au
> L11:     Agent[Claude Code / Codex] --> CLI[Lorevell CLI]

## 星数曲线

```mermaid
xychart-beta
    title "archit15singh/lorevell 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 24 --> 26
    line [25, 25]
```

2026-11-26 25 → 2026-12-25 25（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `9ee3cf14ee61` · [字段定义](../../DATASET.md)*
