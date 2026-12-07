# oliver-kriska/scribe

⭐ 71 · Go · MIT · 推送 2026-12-04 · [GitHub](https://github.com/oliver-kriska/scribe) · [官网](https://getscribe.dev/) · 个人维护

**开发者本地知识库：LLM 自动从代码与会话中沉淀可复用经验**

scribe 是 Go 编写的单二进制 CLI，从 git 仓库、ccrider 索引的编码 agent 会话（Claude Code、Codex CLI、Amp 等）与 iMessage 自发书签中抽取知识，编译为 markdown wiki，由 qmd 提供语义检索。通过 cron/LaunchAgents 定时执行提交、抽取、lint、去重、身份聚类与 Dream 整合等任务。`scribe init` 向 Claude Code/Codex/Amp 配置文件写入提示块，使 agent 在回答前先查询 KB。LLM 步骤经 llm: provider 块配置，默认 Anthropic Claude，可切换至本地 Ollama 离线运行；KB 为用户自有 git 仓库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从 git 仓库、ccrider 会话索引、iMessage 书签三类来源自动抽取知识
- cron 定时任务体系：每小时提交、每日 lint/健康报告、每周 Dream 整合
- 向 Claude Code/Codex/Amp 写入配置块，agent 回答前先查 KB
- llm: provider 块一行切换 Claude 或本地 Ollama

## 适用场景

- 让编码 agent 跨会话记住项目决策、已否决工具与过往解法
- 多项目间复用研究成果，避免重复调研
- 把发给自己 iMessage 的链接自动收进知识库
- 构建纯 markdown、git 管理的个人 wiki 并用 Obsidian 打开

## 场景标签

`知识库管理` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L3: `scribe` is a single-binary CLI that creates and maintains a personal, LLM-written knowledge base. It continuously e
> L9: Your KB is a private git repo you own. `scribe init` scaffolds it from embedded templates; you pick the KB name, dom
> L83: ## Install

## 星数曲线

```mermaid
xychart-beta
    title "oliver-kriska/scribe 星数(近 5 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-28", "2026-12-03", "2026-12-07"]
    y-axis "stars" 66 --> 72
    line [67, 69, 70, 71, 71]
```

2026-11-07 67 → 2026-12-07 71（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `86dfcd26b799` · [字段定义](../../DATASET.md)*
