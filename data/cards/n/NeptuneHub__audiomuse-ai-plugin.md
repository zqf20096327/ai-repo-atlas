# NeptuneHub/audiomuse-ai-plugin

⭐ 152 · C# · AGPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/NeptuneHub/audiomuse-ai-plugin) · 组织维护

**将 AudioMuse-AI 音乐声学分析功能集成到 Jellyfin 的插件**

作为 Jellyfin 的插件，把 AudioMuse-AI 核心应用的分析、聚类、声学指纹等定时任务接入 Jellyfin 前端，并提供与 AudioMuse-AI API 1:1 映射的端点，前端开发者可直接调用 Jellyfin 端点获取相似曲目、路径播放列表等功能。安装需在 Jellyfin 插件目录添加 manifest 后安装，且必须另行部署 AudioMuse-AI 核心容器并配置其端点。自行构建需 dotnet-sdk-8.0。支持 Jellyfin Web、Finamp、Symfonium 等多个前端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供与 AudioMuse-AI API 1:1 映射的 Jellyfin 端点
- 集成每日分析、每周聚类与声学指纹定时任务
- 支持 InstantMix 及相似曲目、Find Path、创建播放列表等 API
- 提供多媒体服务器（multi-server）配置支持

## 适用场景

- 在 Jellyfin 中基于声学分析生成即时混音播放列表
- 前端应用通过 Jellyfin 端点直接获取相似曲目
- 管理多媒体服务器场景下的音乐发现任务

## 场景标签

 · 领域:媒体服务器/音乐工具

## 证据(README 行号)

> L10: **AudioMuse-AI-Plugin** is a Jellyfin plugin that integrates core AudioMuse-AI features into the Jellyfin front-end
> L28: > * After installation, the AudioMuse-AI-Plugin must be configured with the correct AudioMuse-AI endpoint. Make sur
> L83: dotnet restore && dotnet publish -c Release -o ./publish

## 星数曲线

```mermaid
xychart-beta
    title "NeptuneHub/audiomuse-ai-plugin 星数(近 6 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-23", "2026-11-30", "2026-12-13", "2026-12-19"]
    y-axis "stars" 147 --> 153
    line [148, 149, 150, 151, 152, 152]
```

2026-11-20 148 → 2026-12-19 152（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `cee1990c3128` · [字段定义](../../DATASET.md)*
