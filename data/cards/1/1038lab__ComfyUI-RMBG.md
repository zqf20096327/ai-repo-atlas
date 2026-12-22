# 1038lab/ComfyUI-RMBG

⭐ 2,298 · Python · GPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/1038lab/ComfyUI-RMBG) · [官网](https://1038lab.github.io/ComfyUI-RMBG/) · 组织维护

**ComfyUI 背景去除与分割节点集：抠图、matting、视频去背**

面向 ComfyUI 用户的自定义节点包，提供图像与视频背景去除、alpha matting 与目标分割功能，集成 BiRefNet V2、RMBG-2.0/3.0、SAM/SAM2/SAM3、Florence-2、YOLO、GroundingDINO、AlphaAnything 等多类模型，共约 50 个节点。支持文本提示分割（标签式与自然语言）、批量处理、实时背景替换、VRAM 即时卸载、macOS MPS 加速，并提供 7 语言 UI 翻译；模型文件在首次使用时自动下载。安装需满足 requirements.txt 依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 集成 BiRefNet、RMBG、SAM3、YOLO、Florence-2 等多类分割与 matting 模型
- 支持文本提示分割（标签式与自然语言）与批量处理
- 提供视频背景去除（VRMBG）与逐帧 matting 节点
- 支持 unload_model 即时释放 GPU VRAM 与 macOS MPS 加速

## 适用场景

- 为 Stable Diffusion 工作流批量去除图像背景
- 对人像头发、玻璃、烟雾等半透明主体做精细 matting
- 按文本提示分割图像中的特定对象或服装/人脸区域
- 对视频序列做去背并生成透明素材

## 场景标签

`目标检测` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L11: A sophisticated ComfyUI custom node engineered for advanced image background removal and precise segmentation of ob
> L225: - Background Removal (RMBG, BiRefNet V2 & RMBG-3.0 Nodes)
> L237:  - Text-prompted object detection

## 星数曲线

```mermaid
xychart-beta
    title "1038lab/ComfyUI-RMBG 星数(近 22 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 2238 --> 2303
    line [2243, 2244, 2251, 2253, 2256, 2258, 2262, 2264, 2265, 2266, 2269, 2274, 2281, 2284, 2286, 2287, 2288, 2290, 2292, 2293, 2295, 2298]
```

2026-11-23 2,243 → 2026-12-22 2,298（+55）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `d8de601e88ac` · [字段定义](../../DATASET.md)*
