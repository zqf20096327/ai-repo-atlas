# MADEVAL/HumanAI

⭐ 57 · PowerShell · MIT · 推送 2026-11-07 · [GitHub](https://github.com/MADEVAL/HumanAI) · [官网](https://www.skills.sh/madeval/humanai) · 个人维护

**面向 LLM 用户的提示词技能：将 AI 生成文本改写为人类风格，支持 9 种语言**

一个以 SKILL.md 形式分发的系统提示词（skill），可加载到 GPT、Claude、Gemini、DeepSeek 等任意具备系统提示词能力的 LLM，将机器生成文本重写为人类写作风格。核心是 5 阶段管线：cleanup → specificity → tone → rhythm → proofread，提供完整管线、单阶段与仅审计三种模式，含 7 种语气画像与 9 种语言的逐语言标记。用户直接获得改写后的文本输出。安装方式为 Python 安装脚本复制技能目录到 OpenCode/Claude Code 的技能目录，或直接复制 SKILL.md 作为系统提示词；可选 ZeroGPT API 做外部检测评分。伦理条款限制不改写法律、医疗与安全关键文本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 5 阶段改写管线（cleanup → specificity → tone → rhythm → proofread）
- 9 种语言的 AI 指纹标记与烧词清单
- 7 种语气画像（expert/biz/human/social/landing/article/case）
- 可选 ZeroGPT API 外部检测评分脚本

## 适用场景

- 把 AI 生成的博客或落地页文案改写成人类口吻
- 对现有文本做 AI 痕迹审计，只诊断不改写
- 翻译后的文本做本地化母语感润色

## 场景标签

`提示工程` `AI 写作` · 领域:Agent 开发

## 证据(README 行号)

> L14: An AI skill system that rewrites machine-generated text to sound human-written - across 9 languages. Detects and re
> L18: **HUMAN-AI** is a system prompt (skill) for any LLM - GPT, Claude, Gemini, DeepSeek, or any capable model. It trans
> L30: - **Full Pipeline** - 5 stages: cleanup → specificity → tone → rhythm → proofread. Every text passes through. Flexi

## 星数曲线

```mermaid
xychart-beta
    title "MADEVAL/HumanAI 星数(近 9 点)"
    x-axis ["2026-10-29", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-26", "2026-12-01"]
    y-axis "stars" 38 --> 58
    line [39, 42, 39, 46, 49, 51, 56, 57, 57]
```

2026-10-29 39 → 2026-12-01 57（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `cf5bf09135fd` · [字段定义](../../DATASET.md)*
