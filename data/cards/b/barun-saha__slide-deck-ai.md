# barun-saha/slide-deck-ai

⭐ 380 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/barun-saha/slide-deck-ai) · [官网](https://barunsaha-slide-deck-ai.hf.space/) · 个人维护

**用 LLM 与 PDF 输入生成 PowerPoint 幻灯片的助手**

面向需要制作演示文稿的用户：输入主题描述或 PDF 文件，由 LLM 生成结构化 JSON 内容，检索配图后用 python-pptx 组装为 PPTX，支持按模板生成与多轮指令修改（加页/改页）。提供 Python API、CLI 和 Streamlit 网页三种使用方式。模型通过 [前缀]格式指定，在线模式需各服务商 API key，也可通过 Ollama 使用本地离线模型（无 GPU 时推荐 gemma3:1b），离线模式仍需联网下载配图。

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

- 主题描述或 PDF 文件生成完整 PPTX，支持迭代修改
- 支持多家在线 LLM 及 Ollama 离线模型
- 提供 Python API、CLI 与 Streamlit 网页界面
- API key 不存储、不外传

## 适用场景

- 快速为某个主题生成初版演示文稿
- 把已有 PDF 文档转成幻灯片
- 离线/隐私场景下用本地模型生成幻灯片内容

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L22: **SlideDeck AI is your powerful AI assistant** for presentation generation. Co-create stunning, professional slide 
> L32: 1. **AI Content Generation:** Given a topic description, a Large Language Model (LLM) generates the *initial* slide
> L34: 3. **PPTX Assembly:** Subsequently, the powerful `python-pptx` library is used to generate the slides based on the 

## 星数曲线

```mermaid
xychart-beta
    title "barun-saha/slide-deck-ai 星数(近 8 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-19", "2026-11-21", "2026-12-03", "2026-12-04", "2026-12-12", "2026-12-14"]
    y-axis "stars" 377 --> 381
    line [378, 379, 380, 379, 380, 379, 380, 380]
```

2026-11-15 378 → 2026-12-14 380（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `41122da4f4e5` · [字段定义](../../DATASET.md)*
