# NeptuneHub/AudioMuse-AI-NV-plugin

⭐ 598 · Go · AGPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/NeptuneHub/AudioMuse-AI-NV-plugin) · 组织维护

**将 AudioMuse-AI 声学相似功能接入 Navidrome 的插件**

Navidrome 插件（audiomuseai.ndp），把 AudioMuse-AI 核心服务的功能接入 Navidrome 前端，提供 Instant Mix（歌曲相似）、Radio（艺人相似）与艺人信息查询三类接口，通过 getSimilarSongs2/getArtistInfo 等 Subsonic API 暴露给客户端。安装需配置 Navidrome 的 ND_PLUGINS_ENABLED 等 ENV，将发布附件放入插件目录并指向 AudioMuse-AI API URL；可选五种相似引擎（Similar Song、Lyrics by Song、Hyperbolic、DCLAP、Song Alchemy）。版本需与 Navidrome 及 AudioMuse-AI 核心对齐，否则可能报错。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 Subsonic API（getSimilarSongs2/getSimilarSongs/getArtistInfo）向前端提供相似歌曲与相似艺人
- 可选五种 Instant Mix 引擎：Similar Song、Lyrics by Song、Hyperbolic Similarity、DCLAP、Song Alchemy
- 已测试多款前端：Navidrome Web、Substreamer、Tempus、Symfonium、Feishin、Wavio、Vumi
- 源码构建需 Go 与 TinyGo，经 make build/package 生成 wasm 与 ndp 包

## 适用场景

- 在 Navidrome 上对某首歌一键生成 Instant Mix 播放队列
- 在移动/桌面客户端里基于声学相似度开启电台式连续播放
- 查询并展示某艺人的相似艺人信息

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L10: **AudioMuse-AI-NV-Plugin** the a Navidrome plugin that integrates core AudioMuse-AI features into the Navidrome fro
> L13: - Instant Mix - Song similarity
> L71: > - The **Instant Mix Functionality** select choose which AudioMuse-AI engine answer Instant Mix and Sonic Similari

## 星数曲线

```mermaid
xychart-beta
    title "NeptuneHub/AudioMuse-AI-NV-plugin 星数(近 19 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 571 --> 600
    line [573, 574, 577, 579, 581, 579, 580, 581, 582, 585, 586, 587, 589, 591, 592, 593, 596, 598, 598]
```

2026-11-27 573 → 2026-12-26 598（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 low · 依据 README sha `cf9df78726ac` · [字段定义](../../DATASET.md)*
