# omarTBakr/notebookllm-minus

⭐ 15 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/omarTBakr/notebookllm-minus) · 个人维护

**本地优先的开源 NotebookLM 替代品：多格式文档问答并逐条引用出处**

基于 FastAPI 的 RAG 后端与英/阿双语 Web UI，用户可添加 PDF、Word、PowerPoint、epub、表格、图片及链接（含 YouTube）作为来源，通过打字或语音提问，获得带精确出处（页码、行、幻灯片、视频时刻）的回答，并支持网络搜索补充。聊天/嵌入模型、文档库、向量库均可从 .env 切换，可全栈离线运行于本地 Ollama。内置 Studio 生成思维导图、报告、闪卡、测验、幻灯片等，附 Celery 摄取队列、Langfuse/Prometheus 可观测性与护栏开关。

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

- 回答逐条引用来源的精确位置（页、行、幻灯片、视频时刻）
- 所有后端可从 .env 切换，支持完全离线的本地 Ollama 运行
- 阿拉伯语与英语语音对话（Whisper/Piper/Kokoro 本地实现）
- Studio 从笔记本内容生成思维导图、报告、闪卡、测验、幻灯片与信息图

## 适用场景

- 把 PDF、表格、幻灯片等资料汇入笔记本并提问核对出处
- 阿拉伯语文献的检索问答与语音交互
- 从笔记自动生成思维导图、闪卡和学习测验
- 离线环境下自托管基于本地模型的文档问答服务

## 场景标签

`文档问答` `RAG` `语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L16: want, the web — with citations back to the page or moment they came from. A small, deliberately readable RAG backen
> L19: Every backend is swappable from `.env` — chat model, embedding model, document store, vector
> L20: store — and the whole stack runs **offline against a local Ollama** if you want it to. Models

## 星数曲线

```mermaid
xychart-beta
    title "omarTBakr/notebookllm-minus 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-04 15 → 2027-01-02 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `90013da38a70` · [字段定义](../../DATASET.md)*
