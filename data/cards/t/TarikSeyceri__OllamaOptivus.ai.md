# TarikSeyceri/OllamaOptivus.ai

⭐ 20 · JavaScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/TarikSeyceri/OllamaOptivus.ai) · 个人维护

**自托管视频理解服务：本地模型从视频提取摘要与事件分析**

自托管的视频分析服务：以 fast-whisper 转录语音、EasyOCR 读取屏幕文字、YOLO 检测对象，并结合场景切换与人脸表情生成时间线，交给本地 Ollama 语言模型按用户指定 JSON schema 输出摘要、事件、评分等结果，全程在本机 NVIDIA GPU 或 CPU 上运行。提供 Node.js API 与 Python worker 架构，支持异步任务队列、结果缓存、内容去重、API key 鉴权与 OpenAPI 文档，默认配置面向 8 GB 显存 GPU。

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

- 语音转录（99 种语言）+ 屏幕文字 OCR + 对象检测 + 场景/人脸分析融合为时间线
- 本地 Ollama 模型按用户 JSON schema 流式输出结构化结果
- 异步任务队列、分析缓存与内容寻址去重
- 默认安全配置：强制 API key、非 root 只读容器、worker 无外网访问

## 适用场景

- 批量生成带时间戳的视频摘要与事件清单
- 客服通话录像的质量评分与合规检查
- 内网环境中离线分析视频、数据不出本机

## 场景标签

`语音识别` `图像视频处理` `目标检测` `OCR` · 领域:感知与多模态

## 证据(README 行号)

> L15: **Self-hosted video understanding.** Optivus watches a video the way a person would: it transcribes the
> L18: you ask for**: summaries, events with timestamps, call-quality scores, compliance flags. Everything runs on
> L48:   API -->|timeline prompt| O[Ollama · GPU<br/>qwen3.5:4b]

## 星数曲线

```mermaid
xychart-beta
    title "TarikSeyceri/OllamaOptivus.ai 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-31", "2027-01-01"]
    y-axis "stars" 19 --> 22
    line [21, 20, 20]
```

2026-12-03 21 → 2027-01-01 20（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `48ecf8df4402` · [字段定义](../../DATASET.md)*
