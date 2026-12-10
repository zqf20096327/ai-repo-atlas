# JoaquinRuiz/SpecJudge

⭐ 60 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/JoaquinRuiz/SpecJudge) · [官网](https://joaquinruiz.github.io/SpecJudge/) · 个人维护

**读取 SDD 规格文件、本地推荐适配 AI 模型的 CLI**

面向使用 Spec-Driven Development 的开发者：读取项目中的 spec-kit 工件、AGENTS.md、CLAUDE.md、.cursorrules、ADR 等书面上下文，由本地 judge 模型估算项目需求强度，对照 models.yaml 目录中的 40 个模型按适配度排名，同分时按 5:1 混合价格排序。judge 默认经 Ollama 本地运行，也可指向任意 OpenAI 兼容端点；要求每个维度评分引用原文片段并校验引用真实性，无法判定时输出 unsupported。需要 Python 3.11+、uv 与 Ollama 0.5.0+。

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

- judge 默认本地运行（Ollama），specs 不离开本机
- 评分须引用 spec 原文片段，伪造引用的评估整体拒绝
- 输出预算包络（single/escalating 两种执行模式）
- 按 fit 排名而非价格，价格仅用于同分打破

## 适用场景

- SDD 规格完成后选模型实现，避免为用不到的能力付费
- 仅有一份 AGENTS.md 的仓库获得基线需求评估
- 希望模型推荐过程不经过第三方服务

## 场景标签

 · 领域:LLM 基础设施/开发者工具

## 证据(README 行号)

> L5: SpecJudge reads your Spec-Driven Development artifacts and tells you which AI model actually
> L102: **If you'd rather use something else**, the judge is configured by base URL and speaks the
> L162: `rating-rules.yaml` cross that demand against each model's declared capability. The best **fit**

## 星数曲线

```mermaid
xychart-beta
    title "JoaquinRuiz/SpecJudge 星数(近 6 点)"
    x-axis ["2026-11-11", "2026-11-13", "2026-11-16", "2026-12-04", "2026-12-06", "2026-12-10"]
    y-axis "stars" 58 --> 62
    line [59, 61, 60, 59, 60, 60]
```

2026-11-11 59 → 2026-12-10 60（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `d7c413eab131` · [字段定义](../../DATASET.md)*
