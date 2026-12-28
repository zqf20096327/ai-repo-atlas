# JoseEstevez520/curio

⭐ 17 · TypeScript · MIT · 推送 2026-08-24 · [GitHub](https://github.com/JoseEstevez520/curio) · [官网](https://curio-landing-phi.vercel.app) · 个人维护

**本地阅读伴侣：点击文中词汇即就地上下文解释**

基于 React/TypeScript/Vite 的阅读伴侣应用：阅读 LLM 回复或粘贴文章时，点击单词或选取词组即在原位弹出结合上下文的解释，支持逐层深入的组合面板与就地追问。核心是可插拔的 LlmProvider 抽象（本地 Ollama、OpenAI 兼容云端 API、浏览器内置 Gemini Nano），Gen UI 模式由模型从固定组件目录中选取组件并用 Zod 校验数据，校验失败回退为纯文本。附带 Manifest V3 浏览器扩展，以 MIT 许可开源。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 点击/选取词汇即就地弹出结合上下文的解释
- 可插拔后端：本地 Ollama、OpenAI 兼容 API、浏览器内置 Gemini Nano
- Gen UI 组件目录由 Zod 校验，失败回退纯文本
- Manifest V3 浏览器扩展，任意网页可用同一交互

## 适用场景

- 阅读英文文章时即点即查词汇在句中的含义
- 与 LLM 对话时随时点击回复中的术语深入理解
- 离线环境下用 Ollama 本地完成全部解释流程

## 场景标签

 · 领域:阅读/教育工具

## 证据(README 行号)

> L9: **Curio** is a reading companion. Read a reply from an LLM (or paste any article), click a word — or select a phrase
> L50: |**Pluggable brain**|Local **Ollama** or any **OpenAI-compatible** API with your own key (Groq, OpenRouter, LocalAI

## 星数曲线

```mermaid
xychart-beta
    title "JoseEstevez520/curio 星数(近 8 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-16", "2026-12-19", "2026-12-27", "2026-12-28"]
    y-axis "stars" 9 --> 18
    line [10, 11, 12, 14, 15, 16, 17, 17]
```

2026-12-06 10 → 2026-12-28 17（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `cb053ba6235d` · [字段定义](../../DATASET.md)*
