# VikramxD/Video-Upscaling-Suite

⭐ 13 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/VikramxD/Video-Upscaling-Suite) · 个人维护

**ComfyUI 节点与 Modal API 形式的视频超分与后期处理套件**

围绕 ComfyUI 与 Modal serverless API 的视频处理套件，覆盖去隔行/降噪/稳定、最高 4x/4K 超分（FlashVSR+、ReCaVSR、Kandinsky VSR 2.0、SeedVR2、Real-ESRGAN 等）、人脸修复（VividFace）、插帧至 240fps（RIFE/FILM）与 FFmpeg 后期导出。安装方式为 git clone 源码并 pip 安装依赖；AI 模型路径需 CUDA GPU，Modal 部署按账号计费。README 标注为早期版本：人脸修复、插帧与 API 部署尚未在 GPU 上完整测试。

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

- 提供 ComfyUI 自定义节点与 Modal serverless API 两种使用方式
- 集成六个超分模型，最高支持 4x 放大与 4K 输出
- 按镜头切分并行处理长视频，GPU 空闲自动关停
- 提供命令行本地运行路径（lanczos 模式无需 GPU）

## 适用场景

- 修复和放大老旧或压缩损坏的视频素材
- 在 ComfyUI 工作流中做超分与人脸修复
- 通过 Modal API 批量处理视频并导出 H.264/ProRes 等格式

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L3:  Open-source video upscaling and post-production in one place
> L40: |**Upscale**|Up to 4x, and up to 4K depending on the model|FlashVSR+, ReCaVSR, RelayVSR, Kandinsky VSR 2.0, SeedVR2

## 星数曲线

```mermaid
xychart-beta
    title "VikramxD/Video-Upscaling-Suite 星数(近 2 点)"
    x-axis ["2026-12-26", "2027-01-02"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-26 13 → 2027-01-02 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `4f66ba7e8736` · [字段定义](../../DATASET.md)*
