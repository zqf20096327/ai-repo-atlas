# wiltodelta/remove-ai-watermarks

⭐ 6,786 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/wiltodelta/remove-ai-watermarks) · [官网](https://raiw.cc) · 个人维护

**清除自生成图像/视频/音频中 AI 水印与溯源元数据的工具**

面向用户自生成内容的 AI 溯源标记清理工具，以 Python 库、CLI 和 agent skill 形式提供。功能覆盖已知可见水印（Gemini sparkle、Sora、Veo、Seedance 等）移除、通过扩散再生或局部扰动处理不可见像素水印、兼容公开音频水印清理，以及剥离 C2PA/EXIF/XMP/IPTC 等 AI 元数据，并支持批量目录处理与逐文件移除校验。部分不可见水印移除需 CUDA GPU；官方同时在 raiw.cc 提供托管服务，超出 12MP 与不可见移除为付费项目。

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

- 支持图像、视频、音频三类内容的 AI 水印识别与清理
- 识别并移除 C2PA、EXIF、XMP、IPTC 及 TC260 AIGC 等溯源元数据
- 支持 Sora/Veo/Seedance/Doubao/Kling 等多种可见视频水印的选择性 GOP 流拷贝移除
- 提供 Claude Code、Codex、Cursor 等 agent 可用的 skill 安装方式

## 适用场景

- 清理自己生成的 AI 图片中的 Gemini 可见水印
- 批量去除 AI 视频的可见标记与元数据
- 检查音频文件是否含兼容的公开模型水印并清理

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L5: Remove AI provenance marks from images, video, and audio you generated yourself:
> L18: npx skills add wiltodelta/remove-ai-watermarks    # agent skill for Claude Code, Codex, Cursor, and other agents
> L88: |Regenerate an image to disrupt invisible watermarks|`invisible`|Required (CUDA)|

## 星数曲线

```mermaid
xychart-beta
    title "wiltodelta/remove-ai-watermarks 星数(近 26 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 6398 --> 6814
    line [6432, 6447, 6462, 6473, 6480, 6483, 6490, 6520, 6540, 6558, 6570, 6584, 6601, 6618, 6633, 6650, 6655, 6665, 6671, 6696, 6713, 6725, 6753, 6765, 6777, 6780]
```

2026-11-18 6,432 → 2026-12-17 6,780（+348）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `3ff871b7cf45` · [字段定义](../../DATASET.md)*
