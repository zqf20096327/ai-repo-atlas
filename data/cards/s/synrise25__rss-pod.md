# synrise25/rss-pod

⭐ 66 · Go · MIT · 推送 2026-12-19 · [GitHub](https://github.com/synrise25/rss-pod) · [官网](https://rss-pod.ssyserver.com) · 个人维护 · 中文 README

**自托管 RSS 转对话式播客应用，通勤收听资讯**

自托管的 RSS 转播客应用：抓取 RSS 内容（支持直接 RSS、派生 RSS、Jina、Crawl4AI 扩展），调用 OpenAI 兼容 LLM 生成多说话人对话脚本，再以 Edge TTS 或 Azure Speech 合成音频，提供网页播放器与播客 RSS 订阅源。任务进度存于 PostgreSQL（River 队列），支持失败重试与断点续作；音频与脚本存 S3/MinIO。可用单个 Go 二进制或 Docker 容器运行，依赖外部 PostgreSQL 与 S3 兼容存储。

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

- OpenAI 兼容 LLM 生成多说话人对话脚本，支持有序回退与可选内容筛查
- Edge TTS / Azure Speech / Azure MultiTalker 合成，可自定义对话角色与音色
- PostgreSQL + River 持久化进度，重启或临时失败后可从已完成阶段继续
- 提供 Web 播放器与播客 RSS 订阅，中英文界面，含 TOTP 保护的 admin 页面

## 适用场景

- 把没时间读的 RSS 订阅转成播客在通勤路上听
- 自托管定时抓取资讯并自动生成订阅音频
- 对生成内容做筛查过滤，管理单集的可见性与下载

## 场景标签

`语音合成` · 领域:内容生成

## 证据(README 行号)

> L18: rss-pod is a self-hosted RSS-to-podcast app. It uses an OpenAI-compatible LLM to
> L19: turn content into multi-speaker conversations, synthesizes audio with Edge TTS
> L20: or Azure Speech, and provides a web player and podcast RSS feeds. Listen to the

## 星数曲线

```mermaid
xychart-beta
    title "synrise25/rss-pod 星数(近 5 点)"
    x-axis ["2026-11-21", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-20"]
    y-axis "stars" 62 --> 67
    line [63, 64, 65, 66, 66]
```

2026-11-21 63 → 2026-12-20 66（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `4bdc75db9e7c` · [字段定义](../../DATASET.md)*
