# wiltodelta/remove-ai-watermarks

⭐ 6,805 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/wiltodelta/remove-ai-watermarks) · [官网](https://raiw.cc) · 个人维护

**清除自制 AI 生成内容中可见/不可见水印与溯源元数据的工具**

以 Python 库、CLI 和 agent skill 三种形态分发，用于处理用户自有的 AI 生成内容：识别并去除可见水印（Gemini、Sora、Veo、Kling 等视频标记）、通过扩散重生成干扰不可见像素水印、清理兼容的公开音频水印（AudioSeal/WavMark 等）、剥离 C2PA/EXIF/XMP 元数据。按功能拆分为多个 pip extras，不可见水印去除需 CUDA，元数据与可见标记处理可在无 GPU 下运行。作者声明限用于自有内容，并提示部分司法辖区限制去除 AI 标签。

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

- 图像/视频/音频/文本四类介质的水印与元数据处理
- 按功能拆分的 pip extras 安装模式（visible/video/audio/source-classify 等）
- 附带 Apache-2.0 开放权重模型：10 提供方来源分类器与文本改写模型
- 提供 agent skill，可由 Claude Code、Codex、Cursor 等 agent 调用

## 适用场景

- 清理自己生成的 Gemini/Sora/Veo 图片和视频上的可见水印
- 剥离生成文件中的 C2PA 与 AIGC 溯源元数据
- 在本地用 CUDA 扩散重生成去除不可见像素水印

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L5: Remove AI provenance marks from images, video, and audio you generated yourself:
> L62: |Classify likely AI provider and model version from pixels (opt-in, not provenance)|`classify-source`|No|
> L17: uv tool install "remove-ai-watermarks[visible]"   # CLI for visible marks and metadata

## 星数曲线

```mermaid
xychart-beta
    title "wiltodelta/remove-ai-watermarks 星数(近 26 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 6448 --> 6837
    line [6480, 6483, 6490, 6520, 6540, 6558, 6570, 6584, 6601, 6618, 6633, 6650, 6655, 6665, 6671, 6696, 6713, 6725, 6753, 6765, 6777, 6780, 6786, 6793, 6800, 6805]
```

2026-11-22 6,480 → 2026-12-21 6,805（+325）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `60e005d3f107` · [字段定义](../../DATASET.md)*
