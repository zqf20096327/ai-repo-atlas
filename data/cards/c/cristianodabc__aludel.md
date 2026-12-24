# cristianodabc/aludel

⭐ 41 · Elixir · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/cristianodabc/aludel) · [官网](https://hexdocs.pm/aludel) · 个人维护

**Elixir 应用内嵌的 LLM 评测、提示词测试与观测工作台**

面向 Elixir/Phoenix 应用的 LLM 评测工作台：提供提示词版本管理、跨多供应商的模型对比、回归测试套件、红队数据集、质量门禁与观测仪表盘，可通过嵌入 Phoenix 路由或独立发布方式运行。评测支持确定性断言、基于模型的裁判、重复采样（可配 pass reducer）、CSV/JSON 用例导入，CLI 可从 JSON/YAML 清单以 console/JSON/JUnit/GitHub 报告执行套件并接入 CI 门禁。维护者为个人/团队（README 未明示），发布于 Hex.pm。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同一提示词跨 OpenAI、Anthropic、Gemini、Ollama、xAI、Groq、OpenRouter 对比输出、延迟、token 与成本
- ExUnit 断言、JSON/YAML 套件清单、JUnit XML 与 GitHub annotations 报告的 CI 质量门禁
- 版本化红队目录物化与受限生成的对抗用例（须显式审核后导入）
- 滚动分析、Pareto 前沿与失败驱动的提示词建议

## 适用场景

- 为 Elixir 生产 LLM 工作流建立可重复的回归评测套件
- 在 CI 中以质量门禁拦截提示词退化
- 对比多个模型供应商的成本、延迟与质量取舍
- 构建和维护版本化红队对抗测试数据集

## 场景标签

`模型评测` `提示工程` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L8: Aludel is a Phoenix-native LLM evaluation workbench for Elixir applications. It combines prompt testing, model compa
> L21: - Use it inside an existing Phoenix app or run it standalone.

## 星数曲线

```mermaid
xychart-beta
    title "cristianodabc/aludel 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 40 --> 42
    line [41, 41]
```

2026-11-25 41 → 2026-12-24 41（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `afb626b0c781` · [字段定义](../../DATASET.md)*
