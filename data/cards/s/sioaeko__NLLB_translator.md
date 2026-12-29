# sioaeko/NLLB_translator

⭐ 19 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/sioaeko/NLLB_translator) · [官网](https://huggingface.co/spaces/Asanari/nllb-translator) · 个人维护

**自托管多引擎神经翻译 Web 应用：200 种语言本地+云端一键翻译**

FastAPI 后端 + Next.js 前端的多引擎翻译 Web 应用，支持按请求选择引擎：服务器本地运行 NLLB-200、Hy-MT2、TranslateGemma、Qwen 等模型（CTranslate2 int8 / Ollama），也可用自有 key 接入 Gemini、Groq、OpenRouter、OpenAI 云端引擎。提供流式输出、翻译对比、数字核对提示、服务器与浏览器双层缓存、IME 组合输入等待。可通过 Docker Compose 单容器部署或拆分部署到 HuggingFace Space / Vercel。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按请求切换引擎：5 个本地模型（无需第三方 API）+ 多个自有 key 云端引擎
- 200 种语言检索（英文名、FLORES 码、朝鲜语、原生名等）
- NDJSON 流式翻译输出与可中断/缓存机制
- 新增引擎只需实现 TranslationProvider 接口并注册一个文件

## 适用场景

- 在自己的服务器上私有部署多引擎翻译服务
- 对比多个模型对同一段文本的翻译结果
- 为低资源语言（FLORES-200 覆盖的 200 种语言）做翻译

## 场景标签

 · 领域:机器翻译/应用工具

## 证据(README 行号)

> L5: **A multi-engine translator across 200 languages — open models on your own server, or cloud models with your own key
> L19: Pick the translation **engine per request**: **NLLB-200**, Tencent's **Hy-MT2**, **TranslateGemma 4B**, **Qwen3.5 2

## 星数曲线

```mermaid
xychart-beta
    title "sioaeko/NLLB_translator 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-11-30 19 → 2026-12-29 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `fb281d2ab3d8` · [字段定义](../../DATASET.md)*
