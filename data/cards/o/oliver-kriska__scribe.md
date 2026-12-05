# oliver-kriska/scribe

⭐ 71 · Go · MIT · 推送 2026-12-04 · [GitHub](https://github.com/oliver-kriska/scribe) · [官网](https://getscribe.dev/) · 个人维护

**为开发者自动维护 LLM 撰写的个人知识库的 CLI**

单一二进制的 Go CLI，从 git 仓库、ccrider 索引的编码 agent 会话（Claude Code/Codex CLI 等）、iMessage 自发书签和本地文件中提取知识，编译为 markdown wiki，由 qmd 做语义索引。通过 cron/LaunchAgents 定时自动提交、抽取、lint 与整合（含每周 Dream 周期）。经 scribe init 向 Claude Code/Codex/Amp 的用户级配置写入检索指令块，使 agent 会话前先查询知识库。LLM 步骤统一走 llm: 配置块，默认 Anthropic Claude，可一行切换到本地 Ollama。KB 为用户自有的 git 仓库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从 git 仓库、coding-agent 会话（经 ccrider FTS5）与 iMessage 书签自动抽取知识
- 向 ~/.claude/CLAUDE.md 等写入指令块，使 Claude Code/Codex/Amp 会话先查 KB
- cron 全自动维护：定时抽取、lint、冲突消解、身份聚类与每周 Dream 整合
- LLM 提供方一行 yaml 切换：默认 Claude 或 100% 本地 Ollama

## 适用场景

- 让编码 agent 跨会话记住项目决策、已否决的工具与既往解法
- 多个代码库之间复用研究结论与踩坑记录，避免重复调研
- 不想手动记笔记，希望知识库随日常编码自动生长

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L3: `scribe` is a single-binary CLI that creates and maintains a personal, LLM-written knowledge base. It continuously e
> L9: Your KB is a private git repo you own. `scribe init` scaffolds it from embedded templates; you pick the KB name, dom

## 星数曲线

```mermaid
xychart-beta
    title "oliver-kriska/scribe 星数(近 6 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-28", "2026-12-03", "2026-12-05"]
    y-axis "stars" 66 --> 72
    line [68, 67, 69, 70, 71, 71]
```

2026-11-02 68 → 2026-12-05 71（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `b410d865a243` · [字段定义](../../DATASET.md)*
