# DigitalCrateStudio/DigitalCrate

⭐ 4 · Python · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/DigitalCrateStudio/DigitalCrate) · [官网](https://digitalcratestudio.github.io/DigitalCrate/) · 个人维护

**把个人音乐收藏挖成可演奏采样库的本地桌面应用**

面向音乐制作人的本地工具：扫描用户自有的音乐文件，分析节拍、调性与音轨结构，分离 stems 并切出人声、pad、和弦、鼓等采样，按调性、速度、乐器、情绪打标；内置试听、Sketchpad 编排、16 步鼓机、Mashup、和弦建议等功能，可导出文件夹、stems、MIDI、Drum Rack 与 Ableton Live set。搜索与推荐基于 CLAP 嵌入，口味模型从收藏、跳过与收听行为中学习排序。仅支持 Apple Silicon Mac，本地单用户运行，首次启动下载数 GB 模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地挖采样：分离 stems 并按 key/tempo/乐器/情绪自动打标
- 口味模型从 ★/✕、收听与保留行为学习，排序采样、kit 与剪辑建议
- 导出 Ableton Live set、Drum Rack、MIDI 与 stems
- Scout 在 YouTube 上按风格（400 Discogs styles）搜索新素材

## 适用场景

- 从自己收藏的唱片里挖出干净人声、pad、鼓 hit 做采样
- 在 Sketchpad 里按同一 key/tempo 组合采样并一键发到 Ableton
- 让工具按我正在做的曲目推荐调性速度匹配的采样
- 把不同歌曲的 stems 组合成 Mashup

## 场景标签

`推荐系统` · 领域:学习与行业

## 证据(README 行号)

> L7: **Turn your record collection into a playable sample library.** DigitalCrate listens to the music you own, cuts out 
> L150: - ★, ✕, replays, skips, listening time and the parts you keep in Mashup train one shared model. It ranks samples,
> L175: are kept. CLAP embeddings power search, the taste model and "goes well with"; everything runs locally.

## 星数曲线

```mermaid
xychart-beta
    title "DigitalCrateStudio/DigitalCrate 星数(近 2 点)"
    x-axis ["2026-12-19", "2027-01-01"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-19 4 → 2027-01-01 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `5707263b2b0e` · [字段定义](../../DATASET.md)*
