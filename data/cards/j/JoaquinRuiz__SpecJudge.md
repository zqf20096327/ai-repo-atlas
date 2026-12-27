# JoaquinRuiz/SpecJudge

⭐ 61 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/JoaquinRuiz/SpecJudge) · [官网](https://joaquinruiz.github.io/SpecJudge/) · 个人维护

**读取 SDD 规格文档，本地推荐匹配且最省的 AI 模型**

本地优先的 CLI 工具：读取项目的规格驱动开发产物（spec-kit 文件、AGENTS.md、CLAUDE.md、.cursorrules、ADR 等），由本地运行的 judge 模型评估项目在多个维度上的需求强度，再对照 models.yaml 目录中的 41 个模型按能力契合度排序，并在同等契合时按混合价格打破平局。默认 judge 走 Ollama，也可指向任意 OpenAI 兼容端点；每次评分须引用规格原文片段并校验其存在。要求 Python 3.11+ 与 Ollama 0.5.0+；约十八分之一的项目会因无法接地而拒绝作答。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取 spec-kit 产物、AGENTS.md/CLAUDE.md、.cursorrules、ADR 等多来源评估项目需求
- judge 评分须引用规格片段，虚构引用的评估整体作废
- 输出预算包络（default/escalate），支持单模型与逐任务升级两种执行模式
- 本地 judge 默认运行，非本地端点需显式配置且每次运行发出警告

## 适用场景

- 用规格驱动开发定义完项目后，在写代码前选择实现模型
- 按项目复杂度选出足够胜任且成本最低的模型
- 本地私有仓库不出机器即可完成模型选型

## 场景标签

 · 领域:开发者工具/LLM 基础设施

## 证据(README 行号)

> L7: SpecJudge reads your Spec-Driven Development artifacts and tells you which AI model actually
> L105: OpenAI-compatible protocol, so llama.cpp, vLLM, LM Studio and a hosted endpoint all work:
> L166: `rating-rules.yaml` cross that demand against each model's declared capability. The best **fit**

## 星数曲线

```mermaid
xychart-beta
    title "JoaquinRuiz/SpecJudge 星数(近 5 点)"
    x-axis ["2026-11-28", "2026-12-04", "2026-12-06", "2026-12-23", "2026-12-27"]
    y-axis "stars" 58 --> 62
    line [60, 59, 60, 61, 61]
```

2026-11-28 60 → 2026-12-27 61（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `29af45276a1f` · [字段定义](../../DATASET.md)*
