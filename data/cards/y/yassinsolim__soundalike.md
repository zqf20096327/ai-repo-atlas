# yassinsolim/soundalike

⭐ 21 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/yassinsolim/soundalike) · [官网](https://soundalike.yassin.app) · 个人维护

**面向听众的音频相似歌曲发现工具，覆盖约 110 万首歌**

开源音频相似音乐发现系统：对预计算音频表示与节奏、动态、低频等特征做相似度匹配，不使用收听历史排序。可通过 Spotify 的 Spicetify 扩展、网页版、iPhone/Android 伴侣应用或本地命令行工具使用，索引约 110 万首歌（30 秒 Deezer 预览）。生产排序结合 EfficientNet 与 CLAP 两种音频表示，并有语言过滤、版本折叠等护栏。MIT 许可，需 Python 3.9+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 基于音频相似度的候选池加五信号排序（声音、场景、播放列表、旋律、采样）
- Spicetify 扩展带签名验证的运行时更新机制
- Any-song 模式可对目录外的 Deezer 曲目在线嵌入
- 提供本地应用、CLI、网页与多端伴侣应用

## 适用场景

- 在 Spotify 里右键一首歌找听起来相似的歌曲
- 网页上搜索目录外的歌并按纯音频排序
- 本地命令行批量获取相似歌曲列表

## 场景标签

`推荐系统` · 领域:学习与行业

## 证据(README 行号)

> L31: recommender built around audio similarity. It compares precomputed audio
> L36: covers, samples, and shared melodies first, then the songs a small model ranks
> L265: - an EfficientNet-derived representation for timbre and texture;

## 星数曲线

```mermaid
xychart-beta
    title "yassinsolim/soundalike 星数(近 11 点)"
    x-axis ["2026-12-03", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-18", "2026-12-25", "2026-12-27", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 10 --> 22
    line [11, 13, 14, 15, 16, 17, 18, 19, 20, 21, 21]
```

2026-12-03 11 → 2027-01-02 21（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `8dec8ae6ef36` · [字段定义](../../DATASET.md)*
