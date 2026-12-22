# wiltodelta/ComfyUI-remove-ai-watermarks

⭐ 39 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/wiltodelta/ComfyUI-remove-ai-watermarks) · [官网](https://registry.comfy.org/nodes/remove-ai-watermarks) · 个人维护

**ComfyUI 节点包：检测/移除 AI 水印、剥离元数据与修复区域**

面向 ComfyUI 的自定义节点集合，提供可见水印检测与移除、不可见水印（SynthID 等）清除、AI 来源识别、AI 元数据无损剥离、掩码区域修复（cv2/LaMa）以及音频/视频水印清理等节点。图像检测分类器为 CPU-only，不可见水印的扩散再生路径仅支持 CUDA；模型权重首次使用时下载。通过 ComfyUI Manager 或 git clone + pip 安装，许可证为 Apache-2.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 10-provider 合成图检测与生成器版本分类（CPU-only，61.4 MB）
- 支持图像、视频、音频三种模态的水印清理与元数据剥离
- 读取 C2PA/EXIF/XMP/IPTC 来源并输出版本化溯源报告
- 五种 CUDA-only 扩散再生配置（qwen/sdxl/chroma/auto）

## 适用场景

- 清理 AI 生成图像中的可见与不可见生成器水印
- 检查图片/视频/音频是否带有 AI 生成来源标记
- 在 ComfyUI 工作流中对掩码区域做修复填充
- 批量剥离媒体文件中的 AI 元数据

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L3: ComfyUI custom nodes for
> L15: |**AI Image Detector & 10-Provider Classifier (RAIW)**|CPU-only (`61.4 MB`, Apache-2.0) synthetic-image detector an
> L18: |**Identify Provenance (RAIW)**|Reads an original image, video (`.mp4`, `.mov`, `.m4v`, `.mkv`, `.webm`, `.avi`, `.

## 星数曲线

```mermaid
xychart-beta
    title "wiltodelta/ComfyUI-remove-ai-watermarks 星数(近 5 点)"
    x-axis ["2026-11-23", "2026-12-02", "2026-12-04", "2026-12-18", "2026-12-22"]
    y-axis "stars" 34 --> 40
    line [35, 36, 37, 39, 39]
```

2026-11-23 35 → 2026-12-22 39（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `5ad6d56ba411` · [字段定义](../../DATASET.md)*
