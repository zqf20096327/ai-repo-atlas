# kunci115/sanggar

⭐ 25 · Rust · MIT · 推送 2026-12-20 · [GitHub](https://github.com/kunci115/sanggar) · [官网](https://kunci115.github.io/sanggar/) · 个人维护

**本地一句话生成竖屏旁白短片的 Rust 工作室**

用 Rust 编写的本地优先影像工作室：输入一句话或自写场景后，完成写稿、绘图、配音、字幕、成片检查全流程，输出竖屏短片，发布前需人工确认。提供漫画（代码绘制矢量场景）、写实故事（Z-Image + Wan 2.2）、3D 讲解（Blender）、产品广告、图片与片段生成等功能。写作引擎可选本地 Ollama 代理或 Claude，配音可选 ElevenLabs、本地语音或无声。仅支持 Apple Silicon macOS，作者在 M5 16GB 上构建并实测。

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

- 一句话进、竖屏成片出：写稿、绘图、配音、字幕、成片检查一条龙
- 九种写作/配音组合，页面标注哪些数据会离开本机
- 五个 I/O 轻量子库发布到 crates.io（core/ad/models/media/store）
- 提供本地 HTTP API 与 MCP 工具（make_comic、get_pipeline 等）

## 适用场景

- 在 Mac 上离线生成带旁白和字幕的竖屏短片
- 对比本地 Wan 模型与云端 ElevenLabs Veo 的出片效果
- 把工作流接入 MCP 助手或本地 HTTP API 自动化出片
- 自写场景文字快速得到可控的漫画风视频

## 场景标签

`视频生成` `语音合成` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L10: Type an idea, or paste your own scenes. Sanggar writes it, draws it, reads it aloud, adds captions,
> L197: |**Comic** (Make a video)|a topic, or your own scenes, optionally a reference video|vertical film, 720x1280, capti

## 星数曲线

```mermaid
xychart-beta
    title "kunci115/sanggar 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-20", "2026-12-21"]
    y-axis "stars" 24 --> 34
    line [33, 25, 25]
```

2026-12-16 33 → 2026-12-21 25（-8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `12ad79747cac` · [字段定义](../../DATASET.md)*
