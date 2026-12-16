# jaredhuling/DigitalCrate

⭐ 4 · Python · AGPL-3.0 · 推送 2026-12-13 · [GitHub](https://github.com/jaredhuling/DigitalCrate) · 个人维护

**把本地音乐库挖掘成可演奏采样库的音乐制作工具**

读取用户自有的音乐文件，分析节拍、速度与调性，分离出人声、铺底、和弦与鼓等干净片段，并按调性、速度、乐器、情绪打标签；基于星标、跳过与收听行为训练口味模型为未听过的样本排序；内置 sketchpad、16 步鼓机音序器、和弦建议，导出到 Ableton Live 的文件夹、stems、MIDI 与 Live set。仅支持 macOS Apple Silicon，面向 Ableton Live 12，本地单用户运行，首次运行需下载数 GB 模型。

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

- 从自有音乐中挖掘人声/铺底/和弦/旋律/鼓等干净采样并自动打标
- 口味模型基于 ★/✕/收听行为学习，可解释推荐理由与 held-out 准确率报告
- Scout 在 YouTube 搜索新音乐并按 400 种 Discogs 风格打分
- sketchpad、鼓机音序器、和弦建议，导出 stems/MIDI/Drum Rack/Live set

## 适用场景

- 把收藏的黑胶/数字专辑转成可用于制作的采样库
- 为自己的曲目按调性与速度找匹配的采样
- 围绕单个鼓 hit 自动补齐一整套音色包
- 用不同歌曲的 stems 在统一速度调性下拼接 Mashup

## 场景标签

`推荐系统` · 领域:学习与行业

## 证据(README 行号)

> L7: **Turn your record collection into a playable sample library.** DigitalCrate listens to the music you own, cuts out 
> L143: Each track is analyzed for tempo, beats and key, split into stems when drums or bass are in the way, and cut into
> L145: are kept. CLAP embeddings power search, the taste model and "goes well with"; everything runs locally.

## 星数曲线

```mermaid
xychart-beta
    title "jaredhuling/DigitalCrate 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-14", "2026-12-16"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-11-30 3 → 2026-12-16 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `aa33122b158d` · [字段定义](../../DATASET.md)*
