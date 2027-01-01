# can1357/llm-git

⭐ 71 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/can1357/llm-git) · 个人维护

**面向开发者的 LLM 驱动 git commit message 生成 CLI**

名为 lgit 的命令行工具，从 git diff 生成符合 Conventional Commits 规范的提交信息，并支持多提交拆分（compose mode）、CHANGELOG.md 自动维护、整段历史重写为规范提交（带备份）、隔离私有 checkout 的 rebase 与基于 GitHub PR 的合并。通过 Anthropic、OpenAI、OpenRouter 或任意 OpenAI 兼容 API 调用模型；大提交采用并行逐文件 map-reduce 分析避免截断。提供 format 模式在不调用模型的情况下识别各语言的纯格式化改动。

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

- 从 git diff 生成含 type/scope、过去时摘要（≤72 字符）的规范提交信息
- compose 模式将大型暂存变更拆分为多个原子提交
- rewrite 模式将全部历史转换为规范提交并自动备份
- format 模式识别 JS/TS/Python/Rust/Go 等多语言的格式化改动且不调用模型

## 适用场景

- 为暂存的变更自动生成符合 Conventional Commits 的提交信息
- 将旧仓库的提交历史批量重写为规范格式
- 把一次大型改动拆分为多个逻辑提交
- 在 rebase 冲突时借助模型辅助解决可证明的冲突

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L3:  LLM-powered git commit message generator
> L10:  Generates conventional commits from git diffs using Claude AI or any OpenAI-compatible API.
> L22: - **Any LLM provider** — Works with Anthropic, OpenAI, OpenRouter, or any OpenAI-compatible API

## 星数曲线

```mermaid
xychart-beta
    title "can1357/llm-git 星数(近 7 点)"
    x-axis ["2026-12-03", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-22", "2027-01-01"]
    y-axis "stars" 63 --> 72
    line [64, 65, 66, 67, 68, 71, 71]
```

2026-12-03 64 → 2027-01-01 71（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `d92c5667f0f7` · [字段定义](../../DATASET.md)*
