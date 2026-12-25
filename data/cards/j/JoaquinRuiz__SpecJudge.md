# JoaquinRuiz/SpecJudge

⭐ 61 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/JoaquinRuiz/SpecJudge) · [官网](https://joaquinruiz.github.io/SpecJudge/) · 个人维护

**读取开发规格为项目推荐合适 AI 模型的本地 CLI**

SpecJudge 读取项目的 Spec-Driven Development 产物（spec-kit 文件、AGENTS.md、CLAUDE.md、.cursorrules 等），由本地 judge 模型评估项目对模型能力的需求水平，再对照 40 个模型的目录按匹配度排序推荐，同等匹配下按混合价格排序。judge 默认经 Ollama 本地运行，也可指向 OpenAI 兼容端点；每个评级须引用 spec 原文片段并通过存在性校验，引用不存在时整体拒绝。输出预算包络，支持单模型与按任务切换两种模式。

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

- 读取 spec-kit/AGENTS.md/CLAUDE.md/.cursorrules/ADR 等多源上下文估算项目需求
- judge 默认本地运行（Ollama），引用 spec 原文片段并做存在性接地校验
- 对照 40 个模型目录输出 good/overkill/fair/poor 评级与预算包络
- 可配置任意 OpenAI 兼容端点（llama.cpp、vLLM、LM Studio）

## 适用场景

- 在投入 token 实现前决定项目该用哪个 AI 模型
- 按任务复杂度在单模型与逐任务切换模型之间做选择
- 隐私要求下让规格文件不出本机完成模型选型

## 场景标签

 · 领域:开发者工具/LLM 基础设施

## 证据(README 行号)

> L7: SpecJudge reads your Spec-Driven Development artifacts and tells you which AI model actually
> L97: The judge runs **on your machine**, by default and without configuring anything. Your specs — your
> L105: OpenAI-compatible protocol, so llama.cpp, vLLM, LM Studio and a hosted endpoint all work:

## 星数曲线

```mermaid
xychart-beta
    title "JoaquinRuiz/SpecJudge 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-12-04", "2026-12-06", "2026-12-23", "2026-12-25"]
    y-axis "stars" 58 --> 62
    line [60, 59, 60, 61, 61]
```

2026-11-26 60 → 2026-12-25 61（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `b6b1b77d7613` · [字段定义](../../DATASET.md)*
