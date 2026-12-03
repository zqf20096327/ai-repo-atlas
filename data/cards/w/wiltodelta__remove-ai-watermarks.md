# wiltodelta/remove-ai-watermarks

⭐ 6,618 · Python · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/wiltodelta/remove-ai-watermarks) · [官网](https://raiw.cc) · 个人维护

**去除自生成图像/视频/音频 AI 水印与溯源元数据的 Python 库**

面向用户自生成内容的 AI 溯源标记清理工具，提供 Python 库、CLI 与 agent skill 三种形态。功能覆盖：可见水印检测与移除（识别 Gemini、Sora、Veo、Seedance 等 23 种视频标记）、C2PA/EXIF/XMP/IPTC 元数据剥离、兼容公共模型的水印处理（SynthID 签名读取、VideoSeal/AudioSeal 检测）、以及通过扩散重生成破坏不可见水印（需 CUDA）。按功能拆分多个 pip extras 安装，官方托管服务 raiw.cc 提供部分免费与付费档位。声明仅限对自有内容的合法使用。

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

- 识别 23 种可见 AI 视频标记（Sora、Veo、Seedance、Kling 等）并支持选择性 GOP 流拷贝清理
- 读取 C2PA/EXIF/XMP 及 TC260 AIGC 标签等 AI 溯源元数据
- 提供音频水印识别（AudioSeal/WavMark/SilentCipher 等多 scheme）与清理
- 以 agent skill 形式安装到 Claude Code、Codex、Cursor 等 agent

## 适用场景

- 清理自己生成的图片中的 Gemini 可见水印与元数据
- 批量检查视频文件的 AI 溯源标记与 AIGC 元数据
- 识别音频中的公共模型水印并验证输出文件

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L3: Remove AI provenance marks from images, video, and audio you generated yourself:
> L5: - known visible labels such as the Google Gemini sparkle watermark and vendor text marks;
> L8: - C2PA, EXIF, XMP, IPTC, and related AI metadata.
> L73: |Regenerate an image to disrupt invisible watermarks|`invisible`|Required (CUDA)|

## 星数曲线

```mermaid
xychart-beta
    title "wiltodelta/remove-ai-watermarks 星数(近 26 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03"]
    y-axis "stars" 6065 --> 6668
    line [6221, 6227, 6243, 6115, 6317, 6340, 6353, 6361, 6377, 6388, 6401, 6415, 6432, 6447, 6462, 6473, 6480, 6483, 6490, 6520, 6540, 6558, 6570, 6584, 6601, 6618]
```

2026-10-31 6,221 → 2026-12-03 6,618（+397）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `f727a0e4844d` · [字段定义](../../DATASET.md)*
