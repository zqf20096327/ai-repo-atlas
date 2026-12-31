# rudra496/StealthHumanizer

⭐ 280 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/rudra496/StealthHumanizer) · [官网](https://stealthhumanizer.vercel.app/) · 个人维护

**面向学生和写作者的 AI 文本人性化改写工具**

开源的 AI 文本改写工具：通过 4 层流水线（LLM 改写、非 LLM 后处理、多模型链、最终润色）将 AI 生成文本重写，内置 12 指标本地 AI 检测器（困惑度、突发性等）实时评分。默认托管部署按输入长度自动路由：短文本用自训练 BART 模型，长文本经 Ollama 调 gemma3:4b。以 Web 应用（Next.js）与 CLI 双形态提供，支持 35 个 AI 供应商接入、16+ 语言、PDF/DOCX 上传，本地部署需自配 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 4 层人性化改写流水线（LLM 改写+后处理+多模型链+润色）
- 35 个 AI 供应商接入，含 Ollama/LM Studio/vLLM 本地后端
- 内置 12 指标本地 AI 检测评分，无需 API key
- 提供 CLI，支持经本地 Claude Code/Codex 登录态调用

## 适用场景

- 将 ChatGPT 等生成的草稿改写为更自然的行文
- 改写后用内置检测器查看 AI 信号得分
- 通过 CLI 在本地批量处理和检测文本
- 长文（论文、推荐信）的低延迟免费在线改写

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3: **Free, open-source AI text humanizer. No login. No limits.**
> L145: Input Text → Layer 1: LLM Rewrite → Layer 2: Post-Processing → Layer 3: Multi-Model Chain → Layer 4: Final Polish 
> L179: Open http://localhost:3000 and add your API key in Settings. **Gemini is free** — get a key at Google AI Studio.

## 星数曲线

```mermaid
xychart-beta
    title "rudra496/StealthHumanizer 星数(近 21 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 235 --> 284
    line [239, 242, 245, 249, 251, 252, 257, 260, 262, 265, 270, 271, 272, 273, 274, 275, 276, 277, 279, 280, 280]
```

2026-12-02 239 → 2026-12-31 280（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `fc6f02539616` · [字段定义](../../DATASET.md)*
