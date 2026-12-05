# cristianodabc/aludel

⭐ 41 · Elixir · Apache-2.0 · 推送 2026-11-30 · [GitHub](https://github.com/cristianodabc/aludel) · [官网](https://hexdocs.pm/aludel) · 个人维护

**为 Elixir/Phoenix 应用提供 LLM 评测与提示词测试工作台**

Aludel 是面向 Elixir 应用的 Phoenix 原生 LLM 评测工作台，将提示词测试、模型对比、回归套件、红队数据集、质量门禁与 LLM 可观测性整合到可嵌入面板和独立部署中。提供 Dashboard UI、Mix CLI（aludel.install/aludel.seed/aludel.eval）与 Elixir API 三种接口，支持 ExUnit 断言、CI 报告（JUnit/GitHub 注解）、重复采样降级规则、模型裁判与版本化提示词演进分析。需嵌入现有 Phoenix 应用或以独立发布运行。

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

- 同一提示词跨 OpenAI、Anthropic、Gemini、Ollama、xAI、Groq、OpenRouter 对比，输出延迟、token 用量与成本
- 确定性断言与模型裁判结合的评测套件，支持 ExUnit 直接断言与 CI 质量门禁
- 版本化红队目录（提示注入/数据泄露/不安全操作/误信息），生成候选需显式审核才导入
- 每测试用例最多 20 次重复采样，支持 all/any/majority/最低通过率 reducer

## 适用场景

- 为 Elixir 应用的 LLM 调用建立可重复的评测与回归套件
- 在 CI 中以 JSON/YAML 清单无头执行评测并设置质量门禁
- 对比多个供应商模型的成本、延迟与质量权衡（Pareto 分析）
- 用策划的红队数据集检测提示注入与敏感信息泄露

## 场景标签

`提示工程` `模型评测` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L8: Aludel is a Phoenix-native LLM evaluation workbench for Elixir applications. It combines prompt testing, model compa
> L38: |Mix CLI|Install Aludel with `mix aludel.install`; create deterministic demo data with `mix aludel.seed`; execute p

## 星数曲线

```mermaid
xychart-beta
    title "cristianodabc/aludel 星数(近 2 点)"
    x-axis ["2026-11-02", "2026-12-05"]
    y-axis "stars" 40 --> 42
    line [41, 41]
```

2026-11-02 41 → 2026-12-05 41（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `ea533f27fa22` · [字段定义](../../DATASET.md)*
