# wiltodelta/ComfyUI-remove-ai-watermarks

⭐ 39 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/wiltodelta/ComfyUI-remove-ai-watermarks) · [官网](https://registry.comfy.org/nodes/remove-ai-watermarks) · 个人维护

**ComfyUI 节点集：检测 AI 生成内容、去水印、剥离元数据与修复区域**

一组 ComfyUI 自定义节点，围绕 AI 生成内容处理提供十条流水线：合成图像检测与 10 类生成器分类（CPU 上运行的 61.4 MB 分类器）、可见/不可见水印检测与移除、C2PA 等来源溯源读取、AI 元数据无损剥离、掩码区域修复（cv2 或 LaMa 填充）、音频与视频帧水印清理。图像与音视频节点直接操作 ComfyUI 张量；溯源类节点需传入原始文件路径以读取元数据。不可见水印移除的五个 profile 仅支持 CUDA，图像再生依赖 NVIDIA CUDA。通过 ComfyUI Manager 或手动 git clone 安装，权重首次使用时下载。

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

- CPU 上的合成图像检测与 10 提供方生成器/版本分类，输出 JSON 报告
- 读取图像/视频/音频的版本化来源报告（C2PA、EXIF、XMP、IPTC）
- 不可见水印通过扩散再生移除，五种 CUDA-only profile 按来源厂商自动选择
- 音频经神经（dac/snac/encodec）与频谱 profile 清理水印

## 适用场景

- 检测一张图片是否为 AI 生成并推测其生成器
- 批量清理数据集中图像的可见与不可见 AI 水印
- 核验媒体文件内嵌的内容来源凭证（C2PA）
- 在 ComfyUI 工作流中剥离输出文件的 AI 元数据

## 场景标签

`图像视频处理` `目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L3: Detect AI-generated images and estimate the likely generator on CPU.
> L44: |**AI Image Detector & 10-Provider Classifier (RAIW)**|CPU-only (`61.4 MB`, Apache-2.0) synthetic-image detector an
> L84: - All five profiles are CUDA-only: `qwen-zimage` (the default), `qwen21-zimage`

## 星数曲线

```mermaid
xychart-beta
    title "wiltodelta/ComfyUI-remove-ai-watermarks 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-12-02", "2026-12-04", "2026-12-18", "2026-12-24"]
    y-axis "stars" 34 --> 40
    line [35, 36, 37, 39, 39]
```

2026-11-25 35 → 2026-12-24 39（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `5ed2014fedaa` · [字段定义](../../DATASET.md)*
