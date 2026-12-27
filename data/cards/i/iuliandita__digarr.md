# iuliandita/digarr

⭐ 352 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/iuliandita/digarr) · [官网](https://digarr.app) · 个人维护

**自托管音乐发现工具：从听歌历史生成推荐并送入 Lidarr 等目标**

Digarr 是一个自托管的音乐发现应用：连接 ListenBrainz、Last.fm、Spotify、Plex、Jellyfin 等收听与库源后扫描，对艺人/专辑生成带评分的建议，用户预览、批准或拒绝后可发送到 Lidarr、slskd 或导出为 Spotify 及各媒体服务器的播放列表、M3U/XSPF 文件。AI 建议可接入 Anthropic、OpenAI、Gemini、Ollama 或 OpenAI 兼容端点，Lidarr 为可选。以单容器 Docker 方式运行，内置 PGlite 数据库，支持多用户、OIDC/SSO 与 15 种语言。不含下载器或完整播放器。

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

- 发现模式包括 Release Radar（新发行）与 Library Gap-Fill（缺失专辑）
- AI 推荐支持 Anthropic、OpenAI、Gemini、Ollama 与 OpenAI 兼容端点
- 内置 PGlite 数据库，单容器运行
- 多用户实例，支持 OIDC/SSO、审批策略与 15 种语言

## 适用场景

- 根据 ListenBrainz/Last.fm 听歌历史发现新专辑并补全音乐库
- 把发现结果一键送入 Lidarr 或通过 slskd 获取
- 从自有曲库和目录搜索生成并同步播放列表
- 多用户共享一个音乐发现实例并分级审批

## 场景标签

 · 领域:媒体/自托管工具

## 证据(README 行号)

> L11: **Self-hosted music discovery for your library.** Digarr finds artists and albums from your listening history or a 
> L42: |AI recommendations|Anthropic, OpenAI, Gemini, Ollama, OpenAI-compatible endpoints|

## 星数曲线

```mermaid
xychart-beta
    title "iuliandita/digarr 星数(近 12 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-17", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-27"]
    y-axis "stars" 337 --> 353
    line [338, 339, 340, 341, 342, 344, 347, 349, 350, 351, 352, 352]
```

2026-11-28 338 → 2026-12-27 352（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `359a5411a9fc` · [字段定义](../../DATASET.md)*
