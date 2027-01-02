# barun-saha/slide-deck-ai

⭐ 382 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/barun-saha/slide-deck-ai) · [官网](https://barunsaha-slide-deck-ai.hf.space/) · 个人维护

**面向演示制作者的 AI 生成 PowerPoint 幻灯片工具**

SlideDeck AI 依据主题描述调用 LLM 生成结构化 JSON 幻灯内容，用 python-pptx 组装为 PPTX，并按概率下载 Pexels 图片插入；支持基于 PDF 生成、按指令迭代修改、预定义模板与即时下载。提供 Python API、CLI 与 Streamlit Web 界面三种使用方式，也支持从 JSON 文件不经 LLM 直接生成。LLM 通过 [前缀]模型名 格式指定，覆盖多家在线服务及 Ollama 离线模式。运行需 Python 3.11+ 与相应 API key（离线模式需本地安装 Ollama）。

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

- LLM 生成结构化 JSON 后经 python-pptx 组装 PPTX，可选预定义模板
- 支持 PDF 输入生成幻灯片，以及指令式迭代修改与历史记录
- 支持 OpenAI/Azure/Google/SambaNova/Together/OpenRouter 等在线服务与 Ollama 离线模式
- 提供 Python API、CLI（slidedeckai）与 Streamlit Web 界面三种入口

## 适用场景

- 输入主题快速生成一整套 PowerPoint 幻灯片
- 把已有的 PDF 文档转换为演示文稿
- 通过追加指令逐步修改幻灯片内容
- 隐私场景下用本地 Ollama 模型离线生成幻灯内容

## 场景标签

 · 领域:办公/内容生成

## 证据(README 行号)

> L25: **SlideDeck AI is your powerful AI assistant** for presentation generation. Co-create stunning, professional slide 
> L35: 1. **AI Content Generation:** Given a topic description, a Large Language Model (LLM) generates the *initial* slide
> L37: 3. **PPTX Assembly:** Subsequently, the powerful `python-pptx` library is used to generate the slides based on the 

## 星数曲线

```mermaid
xychart-beta
    title "barun-saha/slide-deck-ai 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-12", "2026-12-31", "2027-01-02"]
    y-axis "stars" 378 --> 383
    line [380, 379, 380, 382, 382]
```

2026-12-03 380 → 2027-01-02 382（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `f1e44d212d99` · [字段定义](../../DATASET.md)*
