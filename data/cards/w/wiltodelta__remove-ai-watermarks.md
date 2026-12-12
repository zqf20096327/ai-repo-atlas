# wiltodelta/remove-ai-watermarks

⭐ 6,725 · Python · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/wiltodelta/remove-ai-watermarks) · [官网](https://raiw.cc) · 个人维护

**移除自制图像/视频/音频中 AI 水印与溯源元数据的 Python 库与 CLI**

面向用户自生成内容的 AI 溯源信号处理工具：识别并移除可见 AI 标记（Gemini 火花、Sora/Veo/Seedance/豆包/可灵等）、通过扩散再生破坏不可见像素水印、清理 C2PA/EXIF/XMP/IPTC 元数据，并处理兼容的公开音频水印。以 Python 库、CLI（uv tool install）和 agent skill 三种形态分发，按功能划分多个 extras 安装档位；不可见水印移除依赖 CUDA GPU。声明仅限对自有内容的合法使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 图像/视频/音频三模态的元数据剥离与可见水印移除
- 扩散再生破坏不可见水印（图像需 CUDA，视频支持 Wan 2.1/MPS）
- 10-provider 像素来源分类器（CPU 可跑，配套 Hugging Face 模型）
- 提供 agent skill 形态，可安装到 Claude Code/Codex/Cursor 等 agent

## 适用场景

- 清理自己生成的 AI 图像中的可见水印与元数据
- 批量检测视频文件的 AI 溯源标记
- 检查音频文件中的兼容公开水印并清理

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L3: Remove AI provenance marks from images, video, and audio you generated yourself:
> L6: - invisible pixel watermarks through direct local-format disruption or diffusion regeneration;
> L48: > This is a research project on AI provenance signals, for lawful use on content

## 星数曲线

```mermaid
xychart-beta
    title "wiltodelta/remove-ai-watermarks 星数(近 25 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 6344 --> 6746
    line [6377, 6388, 6401, 6415, 6432, 6447, 6462, 6473, 6480, 6483, 6490, 6520, 6540, 6558, 6570, 6584, 6601, 6618, 6633, 6650, 6655, 6665, 6671, 6696, 6713]
```

2026-11-13 6,377 → 2026-12-12 6,713（+336）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `563e2d3213e2` · [字段定义](../../DATASET.md)*
