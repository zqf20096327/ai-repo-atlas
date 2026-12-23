# kunci115/sanggar

⭐ 25 · Rust · MIT · 推送 2026-12-21 · [GitHub](https://github.com/kunci115/sanggar) · [官网](https://kunci115.github.io/sanggar/) · 个人维护

**让 Mac 用户从一句话生成本地旁白竖版影片的工作室**

以 Rust 编写的本地优先影片生成工作室，在 16 GB Apple Silicon Mac 上运行：输入一句话或自写场景后，完成写作、画面生成、旁白、字幕与成片检查，发布前等待用户确认。提供漫画（代码绘制矢量场景）、写实故事（Z-Image 加 Wan 2.2 5B）、3D 讲解（Blender）、产品广告等多种管线；写手可选云端 Claude 或本地 Ollama 12B 模型，配音可选 ElevenLabs 或本地语音。支持 Web 页面、HTTP API 与 MCP 工具调用。仅支持 macOS Apple Silicon，需 Rust 1.88+ 与 ffmpeg。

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

- 一句话生成含写作、画面、旁白、字幕与成片检查的完整竖版影片
- 本地优先：写手与配音均可选本地模型，无账号且不按视频收费
- 五种 Rust crate（core/ad/models/media/store）发布在 crates.io 供单独使用
- 支持 Web、HTTP API 与 MCP 三种调用方式

## 适用场景

- 在本地 Mac 上从一句话生成带旁白的竖版短片
- 制作漫画风格或写实风格的印尼语故事影片
- 通过 HTTP API 或 MCP 把影片生成接入其他工具
- 用本地模型与本地配音生成不离开本机的影片

## 场景标签

`语音合成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L10: Type an idea, or paste your own scenes. Sanggar writes it, draws it, reads it aloud, adds captions,
> L172: |**Local agent** (Ollama, a 12B model)|text leaves the Mac|**nothing leaves**|**nothing leaves**|
> L197: |**Comic** (Make a video)|a topic, or your own scenes, optionally a reference video|vertical film, 720x1280, capti

## 星数曲线

```mermaid
xychart-beta
    title "kunci115/sanggar 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-20", "2026-12-23"]
    y-axis "stars" 24 --> 34
    line [33, 25, 25]
```

2026-12-16 33 → 2026-12-23 25（-8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `36be0a1e1625` · [字段定义](../../DATASET.md)*
