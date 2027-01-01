# barun-saha/slide-deck-ai

⭐ 382 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/barun-saha/slide-deck-ai) · [官网](https://barunsaha-slide-deck-ai.hf.space/) · 个人维护

**用 LLM 生成 PowerPoint 幻灯片的应用**

输入主题后由 LLM 生成结构化 JSON 的幻灯片内容，按关键词检索图片，再经 python-pptx 组装为 PPTX，支持多轮指令迭代修改与即时下载；也可基于 PDF 或 JSON 文件生成演示文稿。支持 Claude/Gemini/GPT 等多个在线服务商模型，并可经 Ollama 使用本地离线 LLM（需 RUN_IN_OFFLINE_MODE 开启）。以 PyPI 包发布，提供 Python API、CLI 与 Streamlit Web 界面，模型需相应 API key。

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

- LLM 生成结构化 JSON 内容，python-pptx 组装 PPTX，支持多模板
- 支持多轮指令迭代修改并保留指令历史
- 支持 PDF 转 PPTX 与无 LLM 的 JSON 文件直生成
- 经 Ollama 支持本地离线 LLM（离线模式仍需联网取图）

## 适用场景

- 输入主题快速产出一份完整 PPT 初稿
- 把 PDF 文档转成演示文稿
- 在内网/本地自托管 LLM 环境下生成幻灯片
- 通过 JSON 文件不调用 LLM 直接生成 PPTX

## 场景标签

 · 领域:办公/演示文稿生成

## 证据(README 行号)

> L22: **SlideDeck AI is your powerful AI assistant** for presentation generation. Co-create stunning, professional slide 
> L32: 1. **AI Content Generation:** Given a topic description, a Large Language Model (LLM) generates the *initial* slide
> L81: SlideDeck AI stands out by supporting a wide array of LLMs from several online providers—Azure/ OpenAI, Google, Sam

## 星数曲线

```mermaid
xychart-beta
    title "barun-saha/slide-deck-ai 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-12", "2026-12-31", "2027-01-01"]
    y-axis "stars" 378 --> 383
    line [379, 380, 379, 380, 382, 382]
```

2026-12-02 379 → 2027-01-01 382（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `3c29e5454704` · [字段定义](../../DATASET.md)*
