# can1357/llm-git

⭐ 64 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/can1357/llm-git) · 个人维护

**给开发者的 CLI：用 LLM 从 git diff 生成规范 commit message**

名为 lgit 的 Python CLI 工具（PyPI 包 lgit-cli），读取暂存差异后调用 Claude 或任意 OpenAI 兼容 API 生成 Conventional Commits 格式提交信息。除基础生成外，还提供：将大改动拆分为多个原子提交的 compose 模式、把全历史改写为规范提交的 rewrite 模式（自动备份）、不调用模型的格式化提交模式，以及隔离在私有 checkout 中执行、可无模型解决可证冲突的 rebase 与冲突 resolve 命令。面向使用 git 并接入 LLM API 的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 生成 type/scope/过去式摘要（≤72 字符）的 Conventional Commits 消息
- compose 模式将大量暂存改动拆分为多个逻辑原子提交
- rewrite 模式转换整段 git 历史并自动创建备份
- 支持 Anthropic、OpenAI、OpenRouter 或任意 OpenAI 兼容 API

## 适用场景

- 让 AI 为暂存改动起草规范 commit message
- 把仓库全部历史批量改写为 conventional commits
- 将一次大改动拆成多个原子提交并逐个验证
- 用 --fmt 仅提交格式化改动而不调用模型

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3:  LLM-powered git commit message generator
> L10:  Generates conventional commits from git diffs using Claude AI or any OpenAI-compatible API.
> L21: - **Any LLM provider** — Works with Anthropic, OpenAI, OpenRouter, or any OpenAI-compatible API

## 星数曲线

```mermaid
xychart-beta
    title "can1357/llm-git 星数(近 6 点)"
    x-axis ["2026-10-29", "2026-11-06", "2026-11-08", "2026-11-26", "2026-11-30", "2026-12-01"]
    y-axis "stars" 59 --> 65
    line [61, 60, 62, 63, 64, 64]
```

2026-10-29 61 → 2026-12-01 64（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `57b5cd1e0252` · [字段定义](../../DATASET.md)*
