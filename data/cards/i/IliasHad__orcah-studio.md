# IliasHad/orcah-studio

⭐ 1,893 · TypeScript · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/IliasHad/orcah-studio) · [官网](https://orcah.app) · 个人维护

**自托管视频知识库：多模态索引与自然语言搜索视频库**

本地优先的视频知识库（Docker 版，原 Edit Mind）：后台服务监控视频文件并排队进行 AI 分析，包括人脸识别、语音转录、物体与文本检测、场景分析，多模型嵌入后存入 ChromaDB，支持自然语言语义搜索视频或单个场景。完全本地运行以保护隐私；Web 界面管理账户与媒体文件夹。需 Docker Desktop；Docker 版仍在活跃开发中，macOS 原生版（付费闭源）为另一独立产品。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 后台服务自动监控并索引新增视频文件
- 人脸识别、转录、物体/文本检测、场景分析多模态提取
- 基于 ChromaDB 的自然语言语义搜索
- NVIDIA GPU 提供 docker-compose.cuda.yml 配置

## 适用场景

- 本地视频库中用一句话搜出说过某词或出现某人脸的场景
- 自托管环境处理私人视频而不上传云端
- 为剪辑工作流检索素材片段

## 场景标签

`语义搜索` `人脸识别` `图像视频处理` `语音识别` · 领域:知识与检索

## 证据(README 行号)

> L3: **Orcah Studio** (formerly **Edit Mind**) is a local video knowledge base. It indexes your videos, including transcr
> L48: * **AI-Powered Video Analysis:** Extracts metadata like face recognition, transcription, object & text detection, s
> L59: |**ML Sevice**|Python, PyAV, PyTorch, OpenAI Whisper, Google Gemini or Ollama (Used for NLP)|

## 星数曲线

```mermaid
xychart-beta
    title "IliasHad/orcah-studio 星数(近 16 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-17", "2026-12-21", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-31"]
    y-axis "stars" 1866 --> 1895
    line [1868, 1872, 1873, 1874, 1873, 1872, 1873, 1883, 1885, 1886, 1888, 1889, 1890, 1891, 1893, 1893]
```

2026-12-02 1,868 → 2026-12-31 1,893（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `10c2d1f047c7` · [字段定义](../../DATASET.md)*
