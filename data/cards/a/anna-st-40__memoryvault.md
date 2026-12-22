# anna-st-40/memoryvault

⭐ 20 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/anna-st-40/memoryvault) · 个人维护

**自托管视频档案库：自动转录与语义搜索本地视频**

由 API、Worker、前端三个服务组成的自托管视频档案系统：将视频放入指定目录后由 Worker 用 WhisperX 转录，转写结果写入共享 SQLite 数据库，并以嵌入模型生成转录块的语义地图，支持按内容相似度浏览视频。LLM 相关功能通过连接外部 Ollama 实例完成（默认模型 qwen3:8b），嵌入默认使用 microsoft/harrier-oss-v1-0.6b。通过 docker compose 部署，媒体目录经 .env 配置；GPU 加速需在 compose.yml 中改用 CUDA 12.4 的 PyTorch 索引。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- WhisperX 自动转录视频并存入共享 SQLite（WAL 模式）
- 语义地图按内容相似度浏览视频
- 通过 OLLAMA_URL 连接任意可达的 Ollama 实例（局域网/远程/宿主机）
- docker compose 一键部署三服务架构（API/Worker/Frontend）

## 适用场景

- 把家用摄像机/MTS 视频归档成可搜索的本地库
- 用语义搜索按内容查找视频而非按文件名
- 在局域网内自托管管理个人视频档案

## 场景标签

`语义搜索` `语音识别` · 领域:知识与检索

## 证据(README 行号)

> L3: A self-hosted video archive with automatic transcription and a semantic memory map.
> L32: 3. The worker picks them up, remuxes MTS files, transcribes with WhisperX, and writes results to the shared SQLite 
> L58: MemoryVault uses Ollama for LLM-powered features. Set `OLLAMA_URL` in `.env` to point at any reachable Ollama insta

## 星数曲线

```mermaid
xychart-beta
    title "anna-st-40/memoryvault 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-12-02", "2026-12-14", "2026-12-22"]
    y-axis "stars" 17 --> 21
    line [18, 19, 20, 20]
```

2026-11-23 18 → 2026-12-22 20（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `5d0b23f04d3a` · [字段定义](../../DATASET.md)*
