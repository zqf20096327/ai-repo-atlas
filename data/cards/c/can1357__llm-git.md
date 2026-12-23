# can1357/llm-git

⭐ 71 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/can1357/llm-git) · 个人维护

**给开发者用 LLM 生成规范化 git commit 消息的 CLI 工具**

名为 lgit 的 Python CLI 工具，从 git diff 生成符合 conventional commits 规范的提交消息（含 type、scope、过去式摘要）。关键机制包括：将大型暂存变更拆分为多个原子提交的 compose 模式、保留备份的全历史改写 rewrite 模式、无需 LLM 调用的格式化提交 fmt 模式，以及带私有隔离 checkout 和冲突解决的 rebase 流程。通过 uv 从 PyPI 安装，经 Anthropic、OpenRouter 或任何 OpenAI 兼容 API 调用模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从 git diff 生成 ≤72 字符 conventional commit 消息
- compose 模式将大变更拆分为多个逻辑原子提交
- fmt 模式在不调用 LLM 的情况下提交纯格式化变更
- rebase 在私有 checkout 中验证结果后才发布

## 适用场景

- 为暂存的代码变更自动生成规范化提交消息
- 将大型混合变更拆分为多个原子提交
- 把整个 git 历史改写为 conventional commits 格式
- 用 LLM 辅助解决 rebase 冲突

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L10:  Generates conventional commits from git diffs using Claude AI or any OpenAI-compatible API.
> L21: - **Any LLM provider** — Works with Anthropic, OpenAI, OpenRouter, or any OpenAI-compatible API
> L3:  LLM-powered git commit message generator

## 星数曲线

```mermaid
xychart-beta
    title "can1357/llm-git 星数(近 9 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-30", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-22", "2026-12-23"]
    y-axis "stars" 61 --> 72
    line [62, 63, 64, 65, 66, 67, 68, 71, 71]
```

2026-11-24 62 → 2026-12-23 71（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `d8421a5bc574` · [字段定义](../../DATASET.md)*
