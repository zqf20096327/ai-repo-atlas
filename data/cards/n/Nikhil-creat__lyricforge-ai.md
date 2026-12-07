# Nikhil-creat/lyricforge-ai

⭐ 4 · TypeScript · 推送 2026-12-01 · [GitHub](https://github.com/Nikhil-creat/lyricforge-ai) · [官网](https://lyricforge-ai.23641a05k6.workers.dev) · 个人维护

**面向词曲作者的 AI 写歌与歌曲分析工作室**

基于 Next.js 与 FastAPI 的歌曲创作与分析应用：上传音频经 Whisper 转出带时间戳歌词，Song Lab 提供频谱、节奏、调性、情绪估计与 LRC/SRT/TXT 导出；Studio 用 LangGraph agent 起草歌词，支持对自有笔记的混合 RAG、韵脚查找、逐行翻译、卡拉 OK 舞台、FLUX.1 封面图与 MIDI 导出。提供 Cloudflare Workers 免费版和 Docker 本地两种部署路径；CNN 权重默认未训练，需自行提供标签数据训练，歌词转写可能出错需人工校对。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Whisper 时间戳歌词转写，支持 LRC/SRT/TXT/JSON 导出
- LangGraph agent 起草歌词并输出 trace，混合 RAG 引用笔记来源
- CNN 情绪分析（图像/音频）附 Grad-CAM 热力图，自带训练脚本
- Cloudflare 免费版与 Docker（FastAPI+LangGraph）双部署路径

## 适用场景

- 上传自己写的歌，生成带时间戳的可编辑歌词
- 用 AI agent 起草新歌词并对个人笔记做 RAG 检索
- 生成卡拉 OK 视频与歌词封面图
- 分析歌曲的节奏、调性与情绪并导出 MIDI

## 场景标签

`RAG` `语音识别` `AI 写作` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: Upload a song to get its lyrics and details, or write a new one: speech recognition, agentic drafting,
> L11: |Server|One Worker (`worker/`)|FastAPI + LangGraph (`backend/`)|
> L106: |Health|`curl localhost:8000/ready` shows `engine: langgraph` and the mode|

## 星数曲线

```mermaid
xychart-beta
    title "Nikhil-creat/lyricforge-ai 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-07"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-03 4 → 2026-12-07 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `130f6eadb442` · [字段定义](../../DATASET.md)*
