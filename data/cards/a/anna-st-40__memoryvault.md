# anna-st-40/memoryvault

⭐ 20 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/anna-st-40/memoryvault) · 个人维护

**自托管视频归档：自动转录与语义搜索**

由 API、Worker、Frontend 三个服务组成的自托管视频归档系统：用户将视频文件放入媒体目录后触发扫描，Worker 重封装 MTS 文件并用 WhisperX 转录，结果写入共享 SQLite 数据库；转录片段与查询用嵌入模型生成向量，前端以语义地图按内容相似度浏览视频。LLM 功能通过配置指向任一可达的 Ollama 实例（本地/局域网/远程）完成。通过 docker compose 一键启动，可选 CUDA 12.4 GPU 加速。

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

- WhisperX 自动转录并写入共享 SQLite（WAL 模式）
- 嵌入模型驱动的语义地图按内容相似度浏览视频
- LLM 功能通过 OLLAMA_URL 指向任意可达 Ollama 实例
- docker compose up --build 一键部署

## 适用场景

- 将家庭/个人视频库转为可按内容搜索的归档
- 在局域网内用自有 Ollama 实例处理视频转录内容
- 按语义相似度浏览大量视频素材

## 场景标签

`语义搜索` `语音识别` · 领域:知识与检索

## 证据(README 行号)

> L3: A self-hosted video archive with automatic transcription and a semantic memory map.
> L32: 3. The worker picks them up, remuxes MTS files, transcribes with WhisperX, and writes results to the shared SQLite 

## 星数曲线

```mermaid
xychart-beta
    title "anna-st-40/memoryvault 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-14", "2026-12-26"]
    y-axis "stars" 17 --> 21
    line [18, 19, 20, 20]
```

2026-11-27 18 → 2026-12-26 20（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `9e302c807f94` · [字段定义](../../DATASET.md)*
