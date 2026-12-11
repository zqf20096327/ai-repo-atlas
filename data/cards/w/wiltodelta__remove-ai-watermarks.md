# wiltodelta/remove-ai-watermarks

⭐ 6,696 · Python · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/wiltodelta/remove-ai-watermarks) · [官网](https://raiw.cc) · 个人维护

**为自生成内容移除可见/隐形 AI 水印与溯源元数据的工具**

以 Python 库、CLI 与 agent skill 形式发布，针对用户自生成的图像、视频、音频与文本：识别并移除已知可见 AI 标记（Gemini sparkle、Sora/Veo/Kling 等十余种视频标记）、剥离 C2PA/EXIF/XMP/IPTC 与 TC260 AIGC 元数据、通过扩散重生成或局部修补干扰隐形像素水印（需 CUDA）、检测与清理兼容的公开音频水印，并提供基于像素的 10 提供商来源分类。安装采用 uv tool 的 extras 按需组合；官方另有托管服务提供免费与付费档位。声明仅限对自有内容的合法使用。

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

- 图像/视频/音频/文本四类内容的 AI 水印与 C2PA 等元数据处理
- 兼容公开音频水印检测（AudioSeal、wavmark、perth、silentcipher）
- 像素来源分类器独立发行于 Hugging Face（67 MB，CPU 运行）
- 可作 agent skill 安装到 Claude Code、Codex、Cursor 等 agent

## 适用场景

- 清理我自己用 AI 生成的图片上的可见水印和元数据
- 批量检测并移除视频里的 AI 标记与 AIGC 标签
- 检查音频文件是否带公开模型的水印并清理

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L3: Remove AI provenance marks from images, video, and audio you generated yourself:
> L6: - invisible pixel watermarks through direct local-format disruption or diffusion regeneration;
> L60: |Classify likely AI provider and model version from pixels (opt-in, not provenance)|`classify-source`|No|

## 星数曲线

```mermaid
xychart-beta
    title "wiltodelta/remove-ai-watermarks 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 6328 --> 6729
    line [6361, 6377, 6388, 6401, 6415, 6432, 6447, 6462, 6473, 6480, 6483, 6490, 6520, 6540, 6558, 6570, 6584, 6601, 6618, 6633, 6650, 6655, 6665, 6671, 6696, 6696]
```

2026-11-12 6,361 → 2026-12-11 6,696（+335）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `56c0c276b6c1` · [字段定义](../../DATASET.md)*
