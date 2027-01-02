# meylim/WaveSMFA-DyVSR

⭐ 3 · Python · BSD-3-Clause · 推送 2026-12-20 · [GitHub](https://github.com/meylim/WaveSMFA-DyVSR) · [官网](https://meylim.github.io/WaveSMFA-DyVSR/) · 个人维护

**面向动画爱好者的 2×/4× 轻量动漫视频超分模型与工具链**

WaveSMFA-DyVSR 是一个循环结构的动漫视频超分辨率 PyTorch 模型，部署参数约 901K，支持 2× 与 4× 放大，通过 Haar 变换分离频率、门控融合前帧状态、DySample 头预测双线性放大的修正量。提供多条使用路径：桌面应用（Windows/Mac/Linux/Android 安装包，离线 CPU 运行）、Python/ComfyUI/VapourSynth 本地推理（PyPI 包或源码）、以及基于 CUDA+TensorRT+NVENC 的视频导出管线。模型以 PoC 定位发布，README 列明 4× 细线、训练覆盖、运动细节等限制，并给出与 Real-ESRGAN Anime 6B、bicubic 的对比数据与技术报告引用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 循环模型 901,326 部署参数，保留调色板、柔光与线条权重
- 多形态交付：桌面安装包、PyPI 包、ComfyUI/VapourSynth 工作流、源码示例
- TensorRT FP16 引擎导出 + HEVC NVENC 视频管线（BT.709，音频/字幕拷贝）
- 附带与 Real-ESRGAN Anime 6B 的 PSNR/SSIM/LPIPS/时序误差对比与技术报告（Zenodo DOI）

## 适用场景

- 把 540p/1080p 动漫视频放大到 4K 用于观看或剪辑
- 在 ComfyUI 或 VapourSynth 工作流中集成动漫超分节点
- 在 CPU 或低显存 GPU 上离线处理自己的素材
- 研究递归超分架构与轻量化部署参数权衡

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L16: **WaveSMFA-DyVSR** is a lightweight **2× and 4× anime video upscaler**. One recurrent model with **901,326 deployed
> L49: On CPU, `Wave.from_pretrained(scale=2)` downloads and verifies the ONNX graph from Hugging Face. Use 4 for 4×. Both
> L130: Use a separate environment with CUDA-enabled PyTorch 2.6, TensorRT 11.5 and HEVC NVENC. Build engines on the targe

## 星数曲线

```mermaid
xychart-beta
    title "meylim/WaveSMFA-DyVSR 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2027-01-01 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `3bf5408a3f45` · [字段定义](../../DATASET.md)*
