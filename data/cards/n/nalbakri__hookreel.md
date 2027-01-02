# nalbakri/hookreel

⭐ 11 · Python · MIT · 推送 2026-05-03 · [GitHub](https://github.com/nalbakri/hookreel) · 个人维护

**自托管 AI 媒体自动化 Agent：用自然语言替代 arr 套件**

面向家庭媒体服务器的自托管 Agent：用户通过 Telegram 机器人或 Web UI 用自然语言发起影视需求，由 AI 代理完成索引器检索、发布选择、下载、ClamAV 病毒扫描、按 Jellyfin 规范重命名及通知，另支持 RTMP 推流到 Telegram 群内观看、剧集自动追更与已有媒体库导入。保留 Prowlarr、qBittorrent（Gluetun 内）、Gluetun 作为基础设施，替代 Radarr、Sonarr、Jellyseerr 的请求与自动化层。以 Docker Compose 部署，支持 amd64 与 arm64，配置集中在 config/.env。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言媒体请求，支持 Telegram 机器人与 Web UI
- AI 发布选择，模型可插拔（DeepSeek、Ollama、OpenAI 兼容端点）
- 每次下载执行 ClamAV 恶意软件扫描
- Jellyfin 深度链接、媒体库同步与 RTMP 推流至 Telegram

## 适用场景

- 在家庭服务器上用一句话搜索并下载影视资源
- 替代 Radarr/Sonarr/Jellyseerr 的多面板管理流程
- 在 Telegram 群组内直接流式观看已下载影片
- 将既有媒体收藏批量导入并接入 Jellyfin 媒体库

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L8: HookReel is a self-hosted, AI-powered media automation agent. Instead of
> L24: - AI-powered release selection (pluggable model -- DeepSeek, Ollama, any
> L43: - The arr stack already running (Prowlarr, qBittorrent via Gluetun)

## 星数曲线

```mermaid
xychart-beta
    title "nalbakri/hookreel 星数(近 3 点)"
    x-axis ["2026-12-28", "2027-01-01", "2027-01-02"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-28 10 → 2027-01-02 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `758e597073a5` · [字段定义](../../DATASET.md)*
