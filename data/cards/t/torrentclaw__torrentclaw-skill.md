# torrentclaw/torrentclaw-skill

⭐ 15 · Shell · MIT · 推送 2026-12-07 · [GitHub](https://github.com/torrentclaw/torrentclaw-skill) · [官网](https://torrentclaw.com/skill) · 组织维护

**给 AI 编码 agent 用的种子搜索技能：自然语言找片并确认后下载**

TorrentClaw 的官方 agent 技能：在支持 Agent Skills 规范的工具（Claude Code、OpenClaw、Codex CLI、Cline、Roo Code）中以自然语言搜索影视剧种子，聚合 30+ 来源（YTS、EZTV 等），按 0–100 质量分排序，检测本地 Transmission/aria2 客户端，经用户确认后添加磁力链接或保存 .torrent 文件。匿名搜索 30 次/分钟，免费 API key 提高限额，PRO 订阅提供更高配额。安全机制包括下载前显式确认、输入经 URL 编码与校验、API key 存于权限 600 的配置文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨 30+ 种子源搜索，支持分辨率/HDR/音轨/季集等过滤
- 0–100 质量评分（分辨率、codec、做种数、来源可信度）
- 检测 Transmission/aria2 并在确认后添加磁力链接
- TMDB 元数据补充（海报、演职员表）与 11 种语言检索

## 适用场景

- 用自然语言让 agent 找到特定剧集/电影的最佳质量种子
- 确认后直接把磁力链接推到本地 Transmission 或 aria2
- 配合 Sonarr/Radarr 或 Stremio 生态做媒体库检索

## 场景标签

 · 领域:媒体资源检索/agent 工具

## 证据(README 行号)

> L9: **torrentclaw-skill** is the official TorrentClaw skill for AI coding agents. It is for people who already use an ag
> L66: The skill will:

## 星数曲线

```mermaid
xychart-beta
    title "torrentclaw/torrentclaw-skill 星数(近 4 点)"
    x-axis ["2026-12-09", "2026-12-19", "2027-01-01", "2027-01-02"]
    y-axis "stars" 12 --> 16
    line [13, 14, 15, 15]
```

2026-12-09 13 → 2027-01-02 15（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 low · 依据 README sha `ae1b9b8b668a` · [字段定义](../../DATASET.md)*
