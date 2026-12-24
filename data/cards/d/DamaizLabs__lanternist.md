# DamaizLabs/lanternist

⭐ 26 · Python · MIT · 推送 2026-11-02 · [GitHub](https://github.com/DamaizLabs/lanternist) · [官网](https://www.damaizlabs.com/portfolio/automatizar-videos-con-ia/) · 组织维护 · 中文 README

**在自家 PC 上用 Claude Code 生成无人出镜 YouTube 视频的引擎**

面向想做无人出镜（faceless）YouTube 频道的创作者：提供主题与频道，Claude Code 协助写脚本，Lanternist 在本机 GPU 上完成插图、配音、配乐与 1080p 渲染，每集场景以 Python 文件形式由代码生成。关键机制：六个内置 skill 驱动安装、建频道、周更产出等流程，脚本与发布前设人工审批点，默认不自动上传。限制：仅测试于 Windows 11，需 NVIDIA CUDA 卡与高用量 Claude 订阅，闭源的 Nichebend 频道定位引擎不包含在内。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 图像用 Qwen-Image（ComfyUI 本地运行）、语音用 Kokoro/Orpheus（llama.cpp）、音乐用 ACE-Step
- 每集场景写成 Python 文件（escena.py），视频即代码
- 每个视频与缩略图强制携带 C2PA 元数据与不可见水印
- 六个 .claude/skills 技能覆盖安装、建频道、周更产出流程

## 适用场景

- 在自己的 PC 上批量产出无人出镜的 YouTube 科普视频
- 建立带 AI 标识与来源溯源的合规视频频道
- 用 Claude Code 技能半自动化管理从脚本到上传的流程

## 场景标签

`图像生成` `语音合成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: **Faceless YouTube videos, made on your own PC with Claude Code.** Free and open source (MIT).
> L6: Lanternist makes the video on your graphics card: the illustrations, the voice, the music and the 1080p render. What
> L20: - **Images**: Qwen-Image, running in ComfyUI on your PC.

## 星数曲线

```mermaid
xychart-beta
    title "DamaizLabs/lanternist 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-11-27", "2026-12-10", "2026-12-24"]
    y-axis "stars" 23 --> 27
    line [24, 25, 26, 26]
```

2026-11-25 24 → 2026-12-24 26（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `e2d9b6d48c9c` · [字段定义](../../DATASET.md)*
