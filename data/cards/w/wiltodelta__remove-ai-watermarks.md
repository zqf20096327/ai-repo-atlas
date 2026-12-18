# wiltodelta/remove-ai-watermarks

⭐ 6,793 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/wiltodelta/remove-ai-watermarks) · [官网](https://raiw.cc) · 个人维护

**移除自生成图像/视频/音频中 AI 水印与溯源元数据的 CLI 工具**

面向自己生成内容的用户，提供 Python 库、CLI 与 agent skill 三种形态：识别与移除可见 AI 标记（Gemini 星标、Sora/Veo/Kling 等视频标记）、剥离 C2PA/EXIF/XMP/IPTC 元数据、对兼容的公开音频水印做检测与清理；不可见像素水印通过扩散重生成（需 CUDA）处理。按功能拆分为多个 extras 安装档，默认安装仅含元数据能力。声明为研究项目，注明部分地区（含中国）限制移除 AI 标签，另提供付费托管服务版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持图像、视频（MP4/MOV/WebM/MKV 等）、音频三类载体的元数据剥离与可见标记清理
- 提供 agent skill 安装方式（npx skills add），可在 Claude Code/Codex/Cursor 等 agent 中调用
- 按能力拆分 extras：visible/video/audio/detect/qwen-zimage 等十余种安装档
- 含 10 提供商来源分类器（61MB ONNX，CPU 可运行）与本地/MLX/Ollama 文本重写后端

## 适用场景

- 清理自己生成的 AI 图像上的可见水印与元数据
- 批量检查视频文件中的 AIGC 标签并剥离
- 检测音频文件中的公开模型水印并验证输出

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L1: # Remove AI Watermarks
> L5: Remove AI provenance marks from images, video, and audio you generated yourself:
> L17: uv tool install "remove-ai-watermarks[visible]"   # CLI for visible marks and metadata
> L18: npx skills add wiltodelta/remove-ai-watermarks    # agent skill for Claude Code, Codex, Cursor, and other agents

## 星数曲线

```mermaid
xychart-beta
    title "wiltodelta/remove-ai-watermarks 星数(近 26 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 6414 --> 6819
    line [6447, 6462, 6473, 6480, 6483, 6490, 6520, 6540, 6558, 6570, 6584, 6601, 6618, 6633, 6650, 6655, 6665, 6671, 6696, 6713, 6725, 6753, 6765, 6777, 6780, 6786]
```

2026-11-19 6,447 → 2026-12-18 6,786（+339）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `7477c2eb5998` · [字段定义](../../DATASET.md)*
