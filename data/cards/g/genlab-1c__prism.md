# genlab-1c/prism

⭐ 61 · Python · MIT · 推送 2026-10-29 · [GitHub](https://github.com/genlab-1c/prism) · [官网](http://prism.genlab-1c.ru/) · 组织维护

**评测 LLM 生成 1C:Enterprise (BSL) 代码质量的开源基准**

PRISM 是一个可执行的 1C:Enterprise (BSL) 代码生成基准，采用 SMOP 方法（Syntax·Meaning·Optimization·Platform）对生成的代码进行四轴评估，并通过编译器、隐藏测试和针对配置的运行来执行代码。任务分为 A 类（纯 BSL 算法，在 OneScript 中运行）和 B 类（针对 headless-1C Docker 容器中的合成数据库运行的平台任务）。每个任务都有一个必须通过其自身隐藏测试的参考解决方案。结果在模型适配器下方的公共排行榜上发布；L2 专家评估目前处于计划阶段。该项目声明它正处于建立任务库的阶段，并正在征集社区贡献。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- SMOP 四轴评估（S/M/O/P 向量），通过执行而非仅通过 pass/fail 进行验证
- 针对 OpenRouter、GigaChat、YandexGPT 以及任何兼容 OpenAI 的端点（Ollama/vLLM 本地）的模型适配器
- 通过 --mock 进行离线试运行，通过 --max-cost 和 dated price 表进行成本跟踪
- 包含 35 个任务 / 174 个测试用例的数据集，发布在 HuggingFace 上；2,275 次生成和 65 个模型在公共排行榜上

## 适用场景

- 我想知道哪些神经网络能更好地为 1C 编写代码，并获得可复现的结果
- 我想评估 1C 中 vibe coding 的适用性
- 我想通过标签研究特定技能上的模型性能（strings, dates, queries, metadata）
- 我想提交自己的任务并运行模型

## 场景标签

`模型评测` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5:  Исполняемый бенчмарк генерации кода 1С:Предприятие (BSL) с помощью ИИ.
> L47: - **Адаптеры к API моделей** — OpenRouter (Claude, GPT, Gemini, DeepSeek, Qwen, GLM…),
> L90: |**S** — Syntax (Синтаксис)|компилируется ли модуль|парсер BSL Language Server / компилятор 1С|

## 星数曲线

```mermaid
xychart-beta
    title "genlab-1c/prism 星数(近 10 点)"
    x-axis ["2026-10-29", "2026-10-31", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-18", "2026-11-27", "2026-11-30", "2026-12-01"]
    y-axis "stars" 50 --> 62
    line [51, 54, 55, 51, 57, 58, 59, 60, 61, 61]
```

2026-10-29 51 → 2026-12-01 61（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `20ec45b8fdfb` · [字段定义](../../DATASET.md)*
