# gregordinary/rocket-userspace

⭐ 27 · C · MIT · 推送 2026-12-29 · [GitHub](https://github.com/gregordinary/rocket-userspace) · 个人维护

**Rockchip NPU 的用户态驱动与矩阵/算子库**

基于主线 rocket DRM-accel 驱动的用户态库 librocketnpu，分三层：设备 shim、分块多核 matmul、片上 NPU 算子库，可直接编写自定义 NPU 计算；ggml-rocket 后端、tflite-rocket delegate、ort-rocket 执行提供器均链接它。覆盖 fp16/int8/int4/bf16 等精度，含卷积、池化、激活、Transformer/Whisper 原语，可端到端在 NPU 上运行 Whisper 编码器块与 Gemma-4-12B prefill。README 声明主要由 AI（Claude）开发，无质量与更新频率保证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三层结构：设备 shim、分块多核 matmul、on-NPU 算子库
- matmul 支持 fp16/int8/int4/bf16/tf32，int16 经 int8 分解位精确
- 提供 RMSNorm/softmax/注意力等 Transformer 原语，可端到端运行 Whisper 编码器块
- 内置 SigLIP、SAM、ModernBERT 常驻编码器，ModernBERT 支持变长序列批处理

## 适用场景

- 在 RK3588 板子上绕过框架直接编写 NPU 计算程序
- 为 ggml/tflite/ONNX Runtime 提供接入 Rockchip NPU 的后端
- 在 NPU 上跑 Whisper 编码器或 LLM prefill

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L12: rocket-userspace is a userspace driver, a tiled/multicore matmul and an on-NPU op library for
> L19: its own to write custom NPU compute. The `ggml-rocket` ggml backend, the `tflite-rocket` delegate
> L92: - libdrm and pthreads. You don't need an ML framework.

## 星数曲线

```mermaid
xychart-beta
    title "gregordinary/rocket-userspace 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-27", "2027-01-02"]
    y-axis "stars" 24 --> 28
    line [25, 26, 27, 27]
```

2026-12-03 25 → 2027-01-02 27（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `d002d25be415` · [字段定义](../../DATASET.md)*
