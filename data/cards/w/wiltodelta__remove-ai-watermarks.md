# wiltodelta/remove-ai-watermarks

⭐ 6,753 · Python · Apache-2.0 · 推送 2026-12-13 · [GitHub](https://github.com/wiltodelta/remove-ai-watermarks) · [官网](https://raiw.cc) · 个人维护

**清除自生成图像/视频/音频中 AI 水印与溯源元数据的 Python 库**

面向对自己生成内容做清理的用户，提供 Python 库、CLI 与 agent skill 三种形态：识别与移除可见 AI 水印（Gemini 星标、Sora/Veo/Seedance/豆包等视频标记）、破坏不可见像素水印（扩散重生成或局部格式扰动）、清理兼容的公开音频水印、剥离 C2PA/EXIF/XMP/AIGC 等溯源元数据。按功能拆分多个可选依赖组，不可见水印移除需 CUDA；另以 raiw.cc 提供托管服务，标准输出以下免费，超出与不可见移除为付费。声明仅限对自己拥有的内容合法使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖图像、视频、音频、文本四类媒介的标识识别与移除
- 剥离 C2PA/EXIF/XMP/IPTC 及 TC260 AIGC 等溯源元数据
- 不可见水印通过扩散重生成或格式扰动处理（图像需 CUDA）
- 以 uv 安装 CLI，并以 npx skills add 安装为 agent skill

## 适用场景

- 清理我自己用 Gemini/Sora 等生成的图片和视频里的水印
- 批量检查并剥离视频文件中的 AI 溯源元数据
- 把水印处理能力作为技能接入我的编码 agent

## 场景标签

 · 领域:图像/媒体处理工具

## 证据(README 行号)

> L3: Remove AI provenance marks from images, video, and audio you generated yourself:
> L8: - C2PA, EXIF, XMP, IPTC, and related AI metadata.
> L16: npx skills add wiltodelta/remove-ai-watermarks    # agent skill for Claude Code, Codex, Cursor, and other agents

## 星数曲线

```mermaid
xychart-beta
    title "wiltodelta/remove-ai-watermarks 星数(近 25 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 6366 --> 6788
    line [6401, 6415, 6432, 6447, 6462, 6473, 6480, 6483, 6490, 6520, 6540, 6558, 6570, 6584, 6601, 6618, 6633, 6650, 6655, 6665, 6671, 6696, 6713, 6725, 6753]
```

2026-11-15 6,401 → 2026-12-14 6,753（+352）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `10e2e5fda355` · [字段定义](../../DATASET.md)*
