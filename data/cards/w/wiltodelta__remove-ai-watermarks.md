# wiltodelta/remove-ai-watermarks

⭐ 6,777 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/wiltodelta/remove-ai-watermarks) · [官网](https://raiw.cc) · 个人维护

**移除自生成图像/视频/音频中 AI 水印与溯源元数据的工具**

面向对自己生成内容做处理的用户，提供 Python 库、CLI 与 agent skill 三种形态：识别并移除可见 AI 标记（如 Gemini 水印及多款视频产品标记）、通过局部破坏或扩散重生成处理不可见像素水印、清理兼容的公开音频水印、剥离 C2PA/EXIF/XMP 等 AI 元数据。不同功能按 extras 分包安装，不可见水印移除需 CUDA；另有托管服务 raiw.cc，部分功能免费、高分辨率与不可见移除收费。声明仅限 lawful use。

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

- 覆盖图像、视频、音频、文本的 AI 水印与元数据处理命令族
- agent skill 可安装到 Claude Code、Codex、Cursor 等 agent
- 按 extras 分包：metadata/visible/video/audio/source-classify 等
- 附 CPU 端 10 供应商来源分类器与独立开源权重模型

## 适用场景

- 清理我自己生成的图片里的 Gemini 水印和元数据
- 批量处理视频目录，去除可见 AI 标记与 AIGC 元数据
- 检测自生成文件里兼容的公开音频水印并验证输出

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L8: - invisible pixel watermarks through direct local-format disruption or diffusion regeneration;
> L88: |Regenerate an image to disrupt invisible watermarks|`invisible`|Required (CUDA)|

## 星数曲线

```mermaid
xychart-beta
    title "wiltodelta/remove-ai-watermarks 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 6379 --> 6813
    line [6415, 6432, 6447, 6462, 6473, 6480, 6483, 6490, 6520, 6540, 6558, 6570, 6584, 6601, 6618, 6633, 6650, 6655, 6665, 6671, 6696, 6713, 6725, 6753, 6765, 6777]
```

2026-11-17 6,415 → 2026-12-16 6,777（+362）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `a5a3eb0d3f7c` · [字段定义](../../DATASET.md)*
