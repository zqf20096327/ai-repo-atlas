# VikramxD/VEnhancer-ComfyUI-Wrapper

⭐ 13 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/VikramxD/VEnhancer-ComfyUI-Wrapper) · 个人维护

**给 ComfyUI 用户的视频超分与后期处理节点包及 Modal API**

将多个视频超分与人脸修复、补帧模型包装为 ComfyUI 自定义节点，并提供可在 Modal 上部署的 HTTP API 与命令行管道。流程覆盖预处理（去隔行/降噪/稳像）、最高 4x 放大、人脸修复、帧率提升、锐化加 grain 及 H.264/H.265/AV1/ProRes 导出。需 ComfyUI 0.46+；AI 模型需 CUDA GPU。项目处于早期阶段：管道已在 CPU 用占位权重测试，真实模型尚未在 GPU 上运行，Modal API 未部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- ComfyUI 节点覆盖放大、人脸修复、补帧与后期，支持任意长度视频并保留音轨
- Modal API 将长视频按镜头切分、多 GPU 并行处理
- 支持 FlashVSR+、ReCaVSR、RelayVSR、Kandinsky VSR 2.0、SeedVR2、Real-ESRGAN、VividFace、RIFE 等模型
- 提供 8-bit/4-bit 量化权重以适配 16–24 GB GPU

## 适用场景

- 把老旧或压缩损伤的视频修复并放大到 4K
- 给视频补帧提升到高帧率
- 批量恢复视频中的人脸细节
- 通过自建 Modal API 批量处理视频后期任务

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L8:  ComfyUI custom nodes
> L40: |**Upscale**|Up to 4x, and up to 4K depending on the model|FlashVSR+, ReCaVSR, RelayVSR, Kandinsky VSR 2.0, SeedVR2
> L106: The AI models also need a CUDA GPU and some more setup.


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `f8e767e7f137` · [字段定义](../../DATASET.md)*
