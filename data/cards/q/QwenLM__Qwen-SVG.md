# QwenLM/Qwen-SVG

⭐ 3,984 · 推送 2026-12-11 · [GitHub](https://github.com/QwenLM/Qwen-SVG) · 组织维护 · 中文 README

**以纯代码统一生成视觉、语言与音频的多模态方法**

Qwen-SVG 提出用统一的代码表示（SVG）同时生成图像、视频、文本与音频：CodeImage 用 path 与渐变绘制外观，CodeVideo 用 animateTransform 与 CSS 关键帧驱动动画，CodeLanguage 支持 text 排版与 path 笔画书法，CodeAudio 以量化余弦系数（C-DCT，基于 MDCT）编码语音、音效与音乐，并由 JavaScript 解码器重建波形。README 以示例展示各模态生成结果，附论文引用；明确说明受 SVG 表达力限制，尚属初步探索。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单一 SVG 代码文件同时承载视觉、文字与音频
- CodeAudio 用 C-DCT 编码余弦系数，JavaScript 解码器逐步合成波形
- 文本同时支持 <text> 排版与 <path> 笔画书法两种形式
- 示例提供 PNG/MP3/MP4 渲染结果与可下载的 SVG 源文件

## 适用场景

- 了解用代码统一表示多模态信号的生成方法
- 在浏览器中查看、编辑生成的 SVG 场景与音频
- 查阅论文引用以跟进该研究方向

## 场景标签

`多模态` · 领域:感知与多模态

## 证据(README 行号)

> L15: **Qwen-SVG generates vision, language, and audio using a shared representation written entirely in code.**
> L59: CodeAudio represents speech, sound effects, and music through frequency components, energy values, and gain. Each `
> L90: Qwen-SVG goes beyond an attempt to unify vision, language, and audio generation through pure code. It explores a ne

## 星数曲线

```mermaid
xychart-beta
    title "QwenLM/Qwen-SVG 星数(近 20 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1775 --> 4178
    line [1975, 2713, 2979, 3138, 3307, 3360, 3462, 3492, 3513, 3644, 3804, 3838, 3880, 3907, 3922, 3939, 3948, 3971, 3978, 3978]
```

2026-12-12 1,975 → 2027-01-02 3,978（+2,003）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `21a9f1ecc1f7` · [字段定义](../../DATASET.md)*
