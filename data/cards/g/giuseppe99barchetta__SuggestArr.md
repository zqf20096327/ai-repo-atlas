# giuseppe99barchetta/SuggestArr

⭐ 1,437 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/giuseppe99barchetta/SuggestArr) · [官网](https://giuseppe99barchetta.github.io/SuggestArr/) · 个人维护

**媒体服务器用户的自动推荐请求工具：根据观看记录自动向 Radarr/Sonarr 发起下载请求**

SuggestArr 读取 Jellyfin、Plex 或 Emby 的观看历史，通过 TMDb 或任意 OpenAI 兼容 LLM（OpenAI、Ollama、OpenRouter、LiteLLM 等）生成相似内容推荐，并经 Seer 或直接向 Radarr/Sonarr 自动发起请求。支持多用户与请求审批、公共列表导入、下架清理、下一季跟进、内容过滤等自动化流程，提供 Web 界面、REST API 与 Swagger UI。需 Docker 或 Python 3 运行，TMDb API key 为必需，LLM、Trakt、Simkl 等为可选配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从 Jellyfin/Plex/Emby 观看历史生成推荐并自动发起下载请求
- 推荐源可选 TMDb 或任意 OpenAI 兼容 LLM（含本地 Ollama）
- AI Search：用自然语言描述想看的内容并一键请求
- 可选的请求审批、过期请求自动拒绝与清理自动化（默认关闭/干跑）

## 适用场景

- 让家庭媒体服务器根据我看的剧自动补充相似内容
- 给多个用户分别生成推荐并保留审批环节
- 定期导入 MDBList 或 Trakt 公共列表
- 在有人快看完当前季时自动请求下一季

## 场景标签

`推荐系统` · 领域:学习与行业

## 证据(README 行号)

> L17: SuggestArr automates media recommendations and download requests based on what you watch on **Jellyfin**, **Plex** 
> L23: - **TMDb or AI**: similar titles from TMDb, or from any OpenAI-compatible LLM, including a local one such as Ollama

## 星数曲线

```mermaid
xychart-beta
    title "giuseppe99barchetta/SuggestArr 星数(近 22 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 1396 --> 1440
    line [1399, 1400, 1402, 1403, 1405, 1409, 1411, 1414, 1416, 1418, 1420, 1421, 1422, 1423, 1426, 1429, 1430, 1431, 1434, 1435, 1436, 1437]
```

2026-11-29 1,399 → 2026-12-28 1,437（+38）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `0b59a459ac4d` · [字段定义](../../DATASET.md)*
