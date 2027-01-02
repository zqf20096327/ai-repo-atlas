# NeptuneHub/audiomuse-ai-plugin

⭐ 155 · C# · AGPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/NeptuneHub/audiomuse-ai-plugin) · 组织维护

**把 AudioMuse-AI 音乐声学分析接入 Jellyfin 的插件**

一个 Jellyfin 插件，将 AudioMuse-AI 的核心功能集成到 Jellyfin 前端：提供分析、聚类、声学指纹三类定时任务，以及 Instant Mix 即时混排；同时将 AudioMuse-AI 的 API 1:1 映射为 Jellyfin 端点，前端开发者无需代理即可调用。插件依赖独立部署的 AudioMuse-AI 核心容器，安装时需在 Jellyfin 插件目录中配置其端点地址；已列出多个经过测试的前端客户端，支持多媒体服务器配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将 AudioMuse-AI API 1:1 映射为 Jellyfin 端点，前端无需额外代理
- 集成分析（每日）、聚类（每周）、声学指纹（每周）三类定时任务
- 支持 Instant Mix、相似曲目、路径查找、播放列表创建等 API
- 兼容 Jellyfin Web、Finamp、Jellify、Symfonium、Feishin、Wavio 等前端

## 适用场景

- 在 Jellyfin 中基于声学分析实时生成即时混播
- 通过插件 API 为自研前端接入相似曲目与播放列表功能
- 按计划自动对 Jellyfin 音乐库做声学分析与聚类

## 场景标签

 · 领域:媒体服务器/音乐发现

## 证据(README 行号)

> L10: **AudioMuse-AI-Plugin** is a Jellyfin plugin that integrates core AudioMuse-AI features into the Jellyfin front-end
> L28: > * After installation, the AudioMuse-AI-Plugin must be configured with the correct AudioMuse-AI endpoint. Make sur

## 星数曲线

```mermaid
xychart-beta
    title "NeptuneHub/audiomuse-ai-plugin 星数(近 8 点)"
    x-axis ["2026-12-04", "2026-12-13", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2027-01-02"]
    y-axis "stars" 150 --> 156
    line [151, 152, 153, 152, 153, 154, 155, 155]
```

2026-12-04 151 → 2027-01-02 155（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `7d0376bed3c4` · [字段定义](../../DATASET.md)*
