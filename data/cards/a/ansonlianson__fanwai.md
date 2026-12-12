# ansonlianson/fanwai

⭐ 9 · Swift · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/ansonlianson/fanwai) · [官网](https://fanwai.xyz) · 个人维护 · 中文 README

**iPhone 歌曲溯源 App：从正在听的歌找原曲、翻唱与出处**

番外是一个 iPhone App（SwiftUI，iOS 27+），在 Apple Music 播放歌曲时查找其来历及关联的电影、动画、游戏、原曲与翻唱。机制：先查 Wikidata、MusicBrainz、维基百科等公开资料库，剩余关系交给用户接入的大模型联网搜索（DeepSeek 搜索工具或 OpenAI Responses 接口），模型输出需对照引用原文核对后才显示。无账号系统与广告，收藏本地保存；查找可走官方中转服务或自填模型密钥。通过 TestFlight 安装，源码公开但仅供阅读，明确声明不是开源项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 先查 Wikidata/MusicBrainz/维基百科，剩余关系交给大模型联网搜索
- 模型写出的关系和故事会对照引用原文核对，对不上不显示
- 支持 Apple Music 正在播放自动跟随，QQ 音乐/网易云分享链接导入
- 长按生成分享图、作品卡片、关系图与多跳关联

## 适用场景

- 听歌时想知道一首歌改编自哪首原曲、被谁翻唱采样
- 找出电影、动画、游戏里的歌并追溯原声带
- 整理同一部作品里的片头曲、片尾曲与插曲

## 场景标签

 · 领域:音乐/内容发现

## 证据(README 行号)

> L11: 番外是一个 iPhone App。在 Apple Music 放一首歌，它去找这首歌的来历，还有和它有关的电影、动画、游戏、原曲和翻唱。每段故事都带着出处，点开就能看原文。
> L44: 番外先查 Wikidata、MusicBrainz、维基百科这些公开资料库，能确定的关系直接用；剩下的交给你接的大模型联网搜索（DeepSeek 的搜索工具，或 OpenAI Responses 接口自带的网页搜索）。模型写出的关

## 星数曲线

```mermaid
xychart-beta
    title "ansonlianson/fanwai 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-12"]
    y-axis "stars" 2 --> 10
    line [3, 9, 9]
```

2026-12-03 3 → 2026-12-12 9（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `83eac27c179b` · [字段定义](../../DATASET.md)*
