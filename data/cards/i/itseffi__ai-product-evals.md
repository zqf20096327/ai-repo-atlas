# itseffi/ai-product-evals

⭐ 60 · JavaScript · 推送 2026-05-24 · [GitHub](https://github.com/itseffi/ai-product-evals) · 个人维护

**面向 AI 产品的端到端 LLM 评测框架，Provider 无关、Agent 友好**

以 Node.js CLI（run-eval.mjs）为核心的 LLM 评测框架，覆盖定义评测、跨模型/Provider 运行、trace 记录、失败审查、judge 校验的完整流程。支持精确匹配/正则/工具调用/LLM-as-judge/成对 judge/RAG 指标等十余种评估类型，带浏览器审查界面（app.html）、人工标注 schema、A/B 测试与多轮对话评测脚本。特色是 skills 层：以工作流指令指导 AI coding agent 构建、调试、改进评测，经 .claude/skills 与 Codex 插件三路暴露。需 npm 安装运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 10+ 种评估类型：精确/正则/工具调用/LLM-judge/RAG 检索指标/安全检查等
- skills 层为 AI coding agent 提供评测工作流指令，兼容 Claude 与 Codex 插件
- judge 校验机制：人工标签对比、--repeat 稳定性、Cohen's kappa、漂移基线、多数投票面板
- trace 记录与浏览器审查界面，支持标注导出为 gold-label schema

## 适用场景

- 对 AI 产品的 RAG/代码生成/工具调用能力做端到端评测
- 对比不同模型与 Provider 在同一套件上的表现
- 用人工标注校验 LLM judge 的可靠性并跟踪漂移
- 让 AI coding agent 按技能指令维护评测流水线

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L7: - provider-agnostic eval suites in `evals/`
> L8: - a CLI runner in `run-eval.mjs`

## 星数曲线

```mermaid
xychart-beta
    title "itseffi/ai-product-evals 星数(近 5 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-20", "2026-12-25", "2026-12-26"]
    y-axis "stars" 59 --> 64
    line [63, 62, 61, 60, 60]
```

2026-12-05 63 → 2026-12-26 60（-3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `ae1d106b52f3` · [字段定义](../../DATASET.md)*
