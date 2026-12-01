# synrise25/rss-pod

⭐ 66 · Go · MIT · 推送 2026-11-11 · [GitHub](https://github.com/synrise25/rss-pod) · [官网](https://rss-pod.ssyserver.com) · 个人维护 · 中文 README

**自托管应用：将 RSS 内容转成对话式播客供通勤收听**

rss-pod 是一个自托管的 RSS 转播客应用：抓取 RSS 源后经内容扩展（直接 RSS、派生 RSS、Jina、Crawl4AI），用 OpenAI 兼容 LLM 生成多说话人对话脚本，再通过 Edge TTS 或 Azure Speech 合成音频，提供网页播放器与播客 RSS 输出。任务进度存于 PostgreSQL 并支持断点恢复，音频与脚本存 S3/MinIO。可选内容筛选环节在生成前过滤内容；带 TOTP 保护的隐藏管理页。可用单二进制或 Docker 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容 LLM 生成多说话人对话脚本，Edge TTS/Azure Speech 合成音频
- PostgreSQL + River 实现持久化进度、自动重试与阶段级断点恢复
- 有序 LLM fallback 与可选的内容筛选链
- 支持中英文播放器、自定义对话角色与音色、Cron 定时轮询

## 适用场景

- 把订阅的 RSS 文章在通勤路上以播客形式收听
- 自托管服务定期将信息源自动转成每日音频节目
- 对生成内容做筛选，过滤推广文和无实质内容的帖子

## 场景标签

`语音合成` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L18: rss-pod is a self-hosted RSS-to-podcast app. It uses an OpenAI-compatible LLM to
> L19: turn content into multi-speaker conversations, synthesizes audio with Edge TTS
> L20: or Azure Speech, and provides a web player and podcast RSS feeds. Listen to the

## 星数曲线

```mermaid
xychart-beta
    title "synrise25/rss-pod 星数(近 11 点)"
    x-axis ["2026-10-29", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-14", "2026-11-18", "2026-11-19", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-01"]
    y-axis "stars" 30 --> 69
    line [33, 44, 59, 60, 61, 62, 63, 64, 65, 66, 66]
```

2026-10-29 33 → 2026-12-01 66（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `4a4053ba614e` · [字段定义](../../DATASET.md)*
