# kunci115/sanggar

⭐ 25 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/kunci115/sanggar) · [官网](https://kunci115.github.io/sanggar/) · 个人维护

**在 16GB Mac 本地把一句话生成为带旁白的竖屏短片的工作室**

Rust 编写的本地优先影视生成程序：用户输入一句话或自写场景，系统用可选的 writer（Claude 云端 agent、Ollama 本地 12B 模型或用户手写）生成文本，绘制画面（矢量代码绘制或 Z-Image/Wan 2.2 本地模型），配本地或 ElevenLabs 语音与字幕，并对成片做缺陷检查。默认全部在本机运行，无账号、无按条收费；仅 macOS on Apple Silicon，作者在 M5/16GB 上构建与实测。核心程序需从源码构建，五个小型子组件发布在 crates.io。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 一句话输入生成 720x1280 竖屏旁白短片，含字幕与成片缺陷检查
- writer/voice 可组合九种配对，界面标明哪些数据会离开本机
- 五种产品形态：漫画、绘景故事、3D 讲解、产品广告、图/片生成
- 五个子组件发布 crates.io，带 MCP 工具与本地 HTTP API

## 适用场景

- 离线、隐私优先地生成竖屏短片初稿
- 用本地 Ollama writer 与本地语音实现零数据外传的成片
- 对比 ElevenLabs 云端管线与本地方案的输出差异
- 通过 MCP 让助手调用 make_comic 等工具

## 场景标签

`视频生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L10: Type an idea, or paste your own scenes. Sanggar writes it, draws it, reads it aloud, adds captions,
> L60: |Made by|code draws flat vector scenes; no image model|Z-Image still, then Wan 2.2 5B (Q4)|the same, framed closer|
> L197: |**Comic** (Make a video)|a topic, or your own scenes, optionally a reference video|vertical film, 720x1280, capti

## 星数曲线

```mermaid
xychart-beta
    title "kunci115/sanggar 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-20", "2026-12-26"]
    y-axis "stars" 24 --> 34
    line [33, 25, 25]
```

2026-12-16 33 → 2026-12-26 25（-8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `f23e2b2bb3bc` · [字段定义](../../DATASET.md)*
