# wiltodelta/remove-ai-watermarks

⭐ 6,633 · Python · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/wiltodelta/remove-ai-watermarks) · [官网](https://raiw.cc) · 个人维护

**去除自有图像/视频/音频中 AI 水印与溯源元数据的 CLI 工具**

面向用户自生成内容的 AI 溯源标记清理工具，提供 Python 库、CLI 与 agent skill 三种形态。功能覆盖可见水印移除（Gemini 星标及 Sora、Veo、Seedance、豆包等视频标记）、C2PA/EXIF/XMP/IPTC 元数据剥离、兼容公开音频水印清理，以及可选的扩散重建破坏不可见水印（需 CUDA）。按功能拆分为多个 extras 安装，含 10 供应商像素来源分类器。作者声明仅限自有内容合法使用，并提示部分地区限制移除 AI 标签。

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

- 图像/视频/音频的可见水印、不可见水印、AI 元数据三类清理
- C2PA、EXIF、XMP、IPTC 及 TC260 AIGC 标签识别与剥离
- 基于 SynthID、C2PA 等公开溯源格式的 identify 检测
- uv tool install 分模块 extras 安装，并提供 agent skill

## 适用场景

- 清理自己用 Gemini/Sora 等生成的图片上的可见水印
- 剥离自生成视频文件中的 AI 溯源元数据
- 检测并处理自生成音频中的兼容公开水印

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L15: uv tool install "remove-ai-watermarks[visible]"   # CLI for visible marks and metadata
> L104: |Metadata inspection and stripping|`remove-ai-watermarks`|
> L115: |Invisible image removal (needs CUDA)|`remove-ai-watermarks[qwen-zimage]`|

## 星数曲线

```mermaid
xychart-beta
    title "wiltodelta/remove-ai-watermarks 星数(近 26 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 6064 --> 6684
    line [6227, 6243, 6115, 6317, 6340, 6353, 6361, 6377, 6388, 6401, 6415, 6432, 6447, 6462, 6473, 6480, 6483, 6490, 6520, 6540, 6558, 6570, 6584, 6601, 6618, 6633]
```

2026-11-01 6,227 → 2026-12-04 6,633（+406）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `b78220a7f87c` · [字段定义](../../DATASET.md)*
