# wiltodelta/remove-ai-watermarks

⭐ 6,671 · Python · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/wiltodelta/remove-ai-watermarks) · [官网](https://raiw.cc) · 个人维护

**清除自生成图像/视频/音频中 AI 水印与溯源元数据的 CLI**

面向用户自生成内容的 Python 库与 CLI，处理可见 AI 标记（如 Gemini 星标、各厂商文字标）、不可见像素水印（本地格式扰动或扩散重生成）、兼容的公开音频水印，以及 C2PA/EXIF/XMP/IPTC 元数据。支持逐目录批量处理、视频选择性 GOP 流拷贝、文本溯源清理。按功能划分 extras 安装；不可见图像去除需 CUDA。作者声明仅限自有内容的合法使用，并提示部分地区（含中国）限制去除 AI 标签。另有 raiw.cc 托管服务。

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

- 覆盖图像/视频/音频/文本四类介质的溯源识别与清理
- 可见标记去除（Gemini、Sora、Veo、可灵等注册标记）与 C2PA/EXIF/XMP 元数据剥离
- 不可见水印去除经扩散重生成，需 CUDA；音频支持 AudioSeal/wavmark 等方案检测
- 可作为 agent skill 安装（Claude Code/Codex/Cursor 等）

## 适用场景

- 清理我自己生成的图片上残留的 Gemini 可见水印
- 批量剥离导出视频里的 AIGC 元数据标签
- 检查音频文件是否带可检测的公开水印并清理

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L3: Remove AI provenance marks from images, video, and audio you generated yourself:
> L16: npx skills add wiltodelta/remove-ai-watermarks    # agent skill for Claude Code, Codex, Cursor, and other agents
> L73: |Regenerate an image to disrupt invisible watermarks|`invisible`|Required (CUDA)|

## 星数曲线

```mermaid
xychart-beta
    title "wiltodelta/remove-ai-watermarks 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 6283 --> 6699
    line [6317, 6340, 6353, 6361, 6377, 6388, 6401, 6415, 6432, 6447, 6462, 6473, 6480, 6483, 6490, 6520, 6540, 6558, 6570, 6584, 6601, 6618, 6633, 6650, 6655, 6665, 6665]
```

2026-11-08 6,317 → 2026-12-08 6,665（+348）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `87663d4190a7` · [字段定义](../../DATASET.md)*
