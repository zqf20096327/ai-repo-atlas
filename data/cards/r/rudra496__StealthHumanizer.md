# rudra496/StealthHumanizer

⭐ 262 · TypeScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/rudra496/StealthHumanizer) · [官网](https://stealthhumanizer.vercel.app/) · 个人维护

**给需要改写 AI 文本的学生的开源人味化工具**

Web 应用与 CLI：将 AI 生成的文本经 4 层流水线（LLM 重写、非 LLM 后处理、可选多模型链、最终润色）改写为更接近人类写作的文本，并提供 12 项指标的本地 AI 检测评分。支持 35 个 AI 提供商、4 种改写级别、6 种写作风格、9 种文本用途、13 种语气预设，支持 16+ 语言、PDF/DOCX 上传与批量处理。v3 起短文本默认使用自训练的 BART 模型，长文本经 Ollama 使用 gemma3:4b。托管版无需 API key，自部署需在浏览器内配置密钥。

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

- 4 层人味化流水线：LLM 重写 + 500+ 同义词替换等非 LLM 后处理 + 多模型链 + 润色
- 本地 12 指标 AI 检测评分（困惑度、突发性、AI 短语密度等），含热力图与置信区间
- 短文本用自训练 BART 模型 best-of-8 采样，长文本路由到 Ollama 的 gemma3:4b
- 提供 CLI，支持通过本地 Claude Code / Codex 登录态免 API key 运行

## 适用场景

- 把 ChatGPT 生成的草稿改写成更自然的文风
- 改写后在本地查看 AI 信号评分，再一键跳转外部检测器核验
- 批量处理多篇 AI 文本并导出为 TXT/DOCX/PDF

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L5: Transform AI-generated text into natural, human-like writing using multi-pass rewriting, style-aware processing, and
> L87: |**35 AI Providers**|Gemini (free), Google Gemini OAuth, OpenAI, Claude, Groq (free), Mistral, Cohere, Together, Op
> L145: Input Text → Layer 1: LLM Rewrite → Layer 2: Post-Processing → Layer 3: Multi-Model Chain → Layer 4: Final Polish 

## 星数曲线

```mermaid
xychart-beta
    title "rudra496/StealthHumanizer 星数(近 21 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 211 --> 266
    line [215, 216, 218, 221, 223, 224, 228, 229, 231, 236, 238, 239, 242, 245, 249, 251, 252, 257, 260, 262, 262]
```

2026-11-14 215 → 2026-12-13 262（+47）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `e3802d39893f` · [字段定义](../../DATASET.md)*
