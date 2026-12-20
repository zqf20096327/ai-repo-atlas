# dino-zecevic/gitglimpse

⭐ 31 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/dino-zecevic/gitglimpse) · [官网](https://gitglimpse.com) · 个人维护

**开发者 CLI：将 git 历史转成 PR 描述/站会/周报/changelog**

读取本地 git 历史，过滤噪音提交、按分支将提交聚合成任务、提取工单 ID，生成 PR 摘要、站会、周报、changelog 及结构化 JSON。默认模板模式确定性输出、离线可用、无需 API key；可选接本地 LLM（Ollama）或云端 API 生成摘要，并支持读取代码 diff 提供上下文。提供 GitHub Action、GitLab CI、Bitbucket 集成，以及为 Claude Code 和 Cursor 生成 slash-command 文件。限制：仅能看到 git 内的代码变更，工时估算为启发式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 默认模板模式离线运行，无需 API key 与账号
- 支持 Ollama 本地 LLM 与 OpenAI/Anthropic/Gemini 云端 API 可选后端
- 提交任务分组、工单 ID 自动提取、噪音提交过滤
- 多项目模式聚合多个仓库的时间线

## 适用场景

- 从当前分支生成 PR 描述提交到仓库
- 每日站会前汇总自己近期提交
- 按 tag 区间生成 release changelog
- 为团队仓库分发 Claude Code/Cursor slash 命令

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L26: gitGlimpse reads your git history, filters noise, groups commits into logical tasks, extracts ticket IDs, and outpu
> L116: |Template|(default)|Fast, deterministic, no LLM. Works offline.|
> L117: |Local LLM|`--local-llm`|Uses Ollama (must be running on your machine). Privacy-first, fully local.|

## 星数曲线

```mermaid
xychart-beta
    title "dino-zecevic/gitglimpse 星数(近 2 点)"
    x-axis ["2026-12-13", "2026-12-20"]
    y-axis "stars" 30 --> 32
    line [31, 31]
```

2026-12-13 31 → 2026-12-20 31（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `536191518c1c` · [字段定义](../../DATASET.md)*
