# NeptuneHub/AudioMuse-AI-NV-plugin

⭐ 582 · Go · AGPL-3.0 · 推送 2026-11-28 · [GitHub](https://github.com/NeptuneHub/AudioMuse-AI-NV-plugin) · 组织维护

**Navidrome 插件：接入 AudioMuse-AI 声学分析实现实时相似歌曲队列**

将 AudioMuse-AI 的核心功能集成到 Navidrome 前端的插件，提供 Instant Mix（歌曲相似度）、Radio（歌手相似度）与歌手信息三类接口，移动端/前端通过 getSimilarSongs2/getArtistInfo API 映射这些能力。安装方式为下载 release 附带的 .ndp 文件放入 Navidrome 插件目录并配置 ENV 与 API URL；Instant Mix 可在多种引擎（Similar Song、Lyrics、Hyperbolic、DCLAP、Song Alchemy）间选择。构建需 Go 与 TinyGo，版本需与 Navidrome、AudioMuse-AI 核心对齐。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Instant Mix 支持五种相似度引擎（Similar Song/Lyrics/Hyperbolic/DCLAP/Song Alchemy）
- 已测试 Navidrome Web 前端及 Substreamer、Tempus、Symfonium 等多款客户端
- 以 .ndp 插件文件形式从 release 分发，make build/package 产出 wasm 与 ndp

## 适用场景

- 在 Navidrome 上基于声学分析生成实时混播队列
- 让第三方 Subsonic 客户端调用相似歌曲与歌手信息 API
- 按配置切换基于歌词或音频分析的不同相似度引擎

## 场景标签

`推荐系统` · 领域:学习与行业

## 证据(README 行号)

> L10: **AudioMuse-AI-NV-Plugin** the a Navidrome plugin that integrates core AudioMuse-AI features into the Navidrome fro
> L13: - Instant Mix - Song similarity
> L71: > - The **Instant Mix Functionality** select choose which AudioMuse-AI engine answer Instant Mix and Sonic Similari

## 星数曲线

```mermaid
xychart-beta
    title "NeptuneHub/AudioMuse-AI-NV-plugin 星数(近 18 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 553 --> 583
    line [555, 558, 560, 564, 566, 567, 569, 571, 572, 573, 574, 577, 579, 581, 579, 580, 581, 581]
```

2026-11-08 555 → 2026-12-08 581（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `64150f87e6ea` · [字段定义](../../DATASET.md)*
