# SOLRICKS/comfyui-solricks

⭐ 26 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/SOLRICKS/comfyui-solricks) · [官网](https://solricks.com/en) · 组织维护

**给 ComfyUI 用户的 AI 视频生产与 GPU 优化节点包**

一组 ComfyUI 自定义节点，面向 AI 视频生产、后处理与性能优化。包含：模型感知的 GPU 优化器（Fast/Optimize/Monitor 三模式，Triton 内核与显存感知内存管理）、NVIDIA GB10 系统上的 Sol-Attn 注意力后端接入、MiniMax H3 潜空间视频放大（时间分块、空间平铺、音频支持）、TAA+DLAA 反走样（独立 PyTorch 实现，无 NVIDIA 专有 SDK 依赖）、TrueHDR HDR10 增强、视频文字跟踪、人脸身份漂移修复与 CPU 端提示词安全检查。通过 ComfyUI Manager 或克隆到 custom_nodes 安装；节点代码 MIT 许可，模型权重各有独立许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- GPU Optimizer：Fast/Optimize/Monitor 模式，Triton 内核与 VRAM 感知内存管理
- MiniMax H3 潜空间放大：时间分块与空间平铺降低峰值显存，支持音频
- TAA+DLAA 反走样，独立 PyTorch 实现，不含 NVIDIA 专有 DLAA/DLSS SDK
- Shot Repair 自动检测并光流修复 1–4 帧人脸身份漂移

## 适用场景

- 在 ComfyUI 工作流中放大和增强 AI 生成视频
- 减少视频闪烁、抖动与锯齿等后处理问题
- 在 NVIDIA GB10 设备上启用 Sol-Attn 注意力后端
- 生成前拦截受限提示词

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L13: A collection of ComfyUI nodes for AI video production, post-processing, and performance optimization.
> L17: A standalone web interface for local ComfyUI, with workflow discovery, dynamic model and LoRA selection, and batch 

## 星数曲线

```mermaid
xychart-beta
    title "SOLRICKS/comfyui-solricks 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-13", "2026-12-14", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 13 --> 27
    line [14, 15, 16, 24, 26, 26]
```

2026-12-03 14 → 2027-01-02 26（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `9607eaf51ab8` · [字段定义](../../DATASET.md)*
