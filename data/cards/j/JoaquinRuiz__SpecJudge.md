# JoaquinRuiz/SpecJudge

⭐ 61 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/JoaquinRuiz/SpecJudge) · [官网](https://joaquinruiz.github.io/SpecJudge/) · 个人维护

**读取规格文件、本地为开发者推荐适配 AI 模型的 CLI**

SpecJudge 是一个本地优先的命令行工具：读取项目的 Spec-Driven Development 产物（spec-kit 文件、AGENTS.md、CLAUDE.md、.cursorrules、ADR 等），由本地评审模型估算项目在各维度上的需求强度，对照 data/models.yaml 中的 40 个模型目录给出 good/overkill/fair/poor 评级与排序，并展示混合价格。评审默认通过 Ollama 在本机运行，也可配置任意 OpenAI 兼容端点；每个评级须引用规格原文片段，伪造引用的评审整体作废。需要 Python 3.11+、uv 与 Ollama 0.5.0+。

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

- 读取 spec-kit 产物、AGENTS.md/CLAUDE.md、.cursorrules、ADR 等多种上下文来源
- 默认经 Ollama 本机评审，也支持 OpenAI 兼容端点（llama.cpp/vLLM/LM Studio）
- 评审必须引用规格片段并校验存在性，无法支撑时输出 unsupported
- 输出预算包络，支持 single 与 escalating 两种执行模式

## 适用场景

- 在开始实现前为规格选定成本合适的实现模型
- 确保规格文件不出本机地完成模型选型
- 按任务复杂度切换模型，避免为机械改动支付高端模型价格

## 场景标签

 · 领域:开发者工具/LLM 基础设施

## 证据(README 行号)

> L5: SpecJudge reads your Spec-Driven Development artifacts and tells you which AI model actually
> L102: **If you'd rather use something else**, the judge is configured by base URL and speaks the
> L163: The judge estimates how demanding your project is across a few dimensions. Declarative rules in

## 星数曲线

```mermaid
xychart-beta
    title "JoaquinRuiz/SpecJudge 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-12-04", "2026-12-06", "2026-12-23", "2026-12-24"]
    y-axis "stars" 58 --> 62
    line [60, 59, 60, 61, 61]
```

2026-11-25 60 → 2026-12-24 61（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `55c7f82feca4` · [字段定义](../../DATASET.md)*
