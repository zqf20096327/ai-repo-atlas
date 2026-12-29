# gregordinary/rocket-userspace

⭐ 27 · C · MIT · 推送 2026-12-01 · [GitHub](https://github.com/gregordinary/rocket-userspace) · 个人维护

**Rockchip NPU 用户态驱动与片上算子库（RK3588/RK3576）**

基于主线 rocket DRM-accel 驱动的自包含 C 库，分三层：/dev/accel/accel0 设备 shim、分片多核 matmul、片上 NPU 算子库。支持 fp16/int8/int4/bf16/tf32 精度与卷积、池化、激活、Transformer/Whisper 原语等算子，可整体驻留 SigLIP/SAM/ModernBERT 编码器。CMake 构建为静态库，供 C 调用；ggml backend、tflite delegate 与 ORT execution provider 链接它。完整验证目标为 RK3588，RK3576 支持子集。README 声明本项目主要由 AI 开发，无质量与更新保证。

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

- 分片/多核/权重驻留 matmul，覆盖 fp16/int8/int4/bf16/tf32
- Transformer 与 Whisper 原语可在 NPU 上端到端运行编码器块
- 提供 ggml backend、tflite delegate、ORT execution provider 链接点
- RK3576 电源管理 hazard 的自处理与 udev 规则

## 适用场景

- 在 RK3588 板子上把 matmul 与算子下沉到 NPU 执行
- 为自研 ggml/tflite/ORT 前端提供 NPU 计算底座
- 在 NPU 上跑 Whisper/SigLIP/SAM 编码器

## 场景标签

 · 领域:嵌入式/硬件加速推理

## 证据(README 行号)

> L17: `librocketnpu` is a self-contained C library in three layers: a thin device shim over
> L19: and runs on its own, as the substrate for custom NPU compute. The `ggml-rocket` ggml backend,
> L31: - **Matmul**: tiled, K-accumulating, fanned across the 3 NPU cores, weights resident. Runs

## 星数曲线

```mermaid
xychart-beta
    title "gregordinary/rocket-userspace 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-10", "2026-12-27", "2026-12-29"]
    y-axis "stars" 24 --> 28
    line [25, 26, 27, 27]
```

2026-11-30 25 → 2026-12-29 27（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `89ad2a182d9c` · [字段定义](../../DATASET.md)*
