# wiltodelta/ComfyUI-remove-ai-watermarks

⭐ 37 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/wiltodelta/ComfyUI-remove-ai-watermarks) · 个人维护

**给 ComfyUI 用户去除 AI 水印与溯源元数据的自定义节点包**

一套 ComfyUI 自定义节点，提供可见水印检测与移除、不可见水印（SynthID 等）清除、C2PA/EXIF 等元数据无损剥离与验证、溯源识别报告，以及基于 MASK 的区域重绘（cv2 或 LaMa 填充）；覆盖图像、视频帧与音频三种模态，并暴露底层库的全部 CLI 操作节点。安装走 ComfyUI Manager 或 git clone + pip，模型权重首次使用时下载。限制：不可见水印的五个 profile 均仅支持 CUDA，无 CPU/MPS 路径；部分模型许可仅限非商业研究用途；溯源类节点需文件路径可被服务端访问。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 图像/视频/音频的可见水印检测与移除，支持 auto 自动检测多类标记
- 读取 C2PA/EXIF/XMP/IPTC 元数据并输出版本化溯源报告
- 无损剥离并验证 AI 元数据，输出清理后文件
- 10 个来源管线分类器与 OCR 文本草案提议节点

## 适用场景

- 清理 Stable Diffusion 等生成图片上的可见与不可见水印
- 去除生成媒体中的 AI 元数据再发布
- 识别图片/视频/音频的生成来源与平台
- 在 ComfyUI 工作流中重绘抹除指定区域

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L3: ComfyUI custom nodes for
> L13: |**Remove Visible Watermark (RAIW)**|Removes every detected registered AI-provenance mark when `mark = auto`, or fo
> L16: |**Remove Invisible Watermark / SynthID (RAIW)**|Diffusion regeneration through the CUDA-only `qwen-zimage`, `qwen2

## 星数曲线

```mermaid
xychart-beta
    title "wiltodelta/ComfyUI-remove-ai-watermarks 星数(近 7 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-11", "2026-11-13", "2026-12-02", "2026-12-04", "2026-12-07"]
    y-axis "stars" 29 --> 38
    line [30, 33, 34, 35, 36, 37, 37]
```

2026-11-07 30 → 2026-12-07 37（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `bd7f6ebe7c96` · [字段定义](../../DATASET.md)*
