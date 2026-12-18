# wiltodelta/remove-ai-watermarks

⭐ 6,786 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/wiltodelta/remove-ai-watermarks) · [官网](https://raiw.cc) · 个人维护

**清除自生成图像/视频/音频中 AI 水印与溯源元数据的工具**

面向用户自有内容的 AI 溯源标记清理工具，提供 Python 库、CLI 与 agent skill 三种形态。功能覆盖：可见水印（如 Gemini sparkle、Sora/Veo/Kling 等视频标记）移除、C2PA/EXIF/XMP/IPTC 元数据剥离、兼容公开音频水印（AudioSeal 等）检测与清理，以及经扩散重生成破坏不可见像素水印（需 CUDA）。按功能拆分为多个 pip extras，作者另以 raiw.cc 提供托管服务（免费档限 12 MP，高级功能付费），并声明仅限对自己拥有内容合法使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持移除 Sora/Veo/Kling 等 15+ 视频平台的可见 AI 标记，含选择性 GOP 流拷贝
- 剥离 C2PA、EXIF、XMP、IPTC 及 TC260 AIGC 标签等溯源元数据
- 音频水印检测支持 audioseal/wavmark/perth/silentcipher 多方案
- 提供 agent skill 形式，可被 Claude Code、Codex、Cursor 等 agent 调用

## 适用场景

- 清理我自己用 Gemini/Sora 生成图片上的可见水印
- 批量剥离视频文件里的 AI 生成溯源元数据
- 检测并清理音频文件中兼容的公开水印方案
- 让 agent 通过 skill 自动执行水印清理流程

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L5: Remove AI provenance marks from images, video, and audio you generated yourself:
> L17: uv tool install "remove-ai-watermarks[visible]"   # CLI for visible marks and metadata
> L82: |Regenerate an image to disrupt invisible watermarks|`invisible`|Required (CUDA)|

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `061fd172b37c` · [字段定义](../../DATASET.md)*
