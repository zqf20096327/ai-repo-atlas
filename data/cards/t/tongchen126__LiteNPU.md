# tongchen126/LiteNPU

⭐ 92 · Python · BSD-2-Clause · 推送 2026-12-22 · [GitHub](https://github.com/tongchen126/LiteNPU) · 个人维护

**面向 FPGA 开发者的开源端到端 NPU 加速器与部署栈**

面向 LiteX FPGA 系统的可配置量化神经网络加速器：提供 Migen/LiteX tile 计算引擎、量化 ONNX 模型编译器、C 推理运行时，以及裸机、RISC-V Linux、PCIe、AXI 四类部署集成。位流按 feature 集构建一次，换模型通过编译 .pkg.bin 包运行时加载，不支持的算子走 CPU 回退。仅支持静态量化 INT8/UINT8 与 W4A8 权重，不执行 FP32/FP16。安装需 Python 3.10+、RISC-V GCC、dtc，生成 FPGA 位流还需厂商工具链（如 Vivado）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | BSD-2-Clause |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 量化 ONNX 图编译为 .pkg.bin 包，一次位流可运行时换模型加载
- 四种部署形态：裸机 SoC、RISC-V Linux、PCIe 主机、AXI IP 导出
- --features 可选 POINTWISE/SPATIAL2D/TRANSFORMER/LOWBIT 模块与预设组合
- 无板卡时可用 mock:// 后端在主机上开发与测试

## 适用场景

- 在 FPGA 上部署摄像头/ISP 直连的量化模型推理
- 为 LiteX SoC 设计接入可配置 NPU 引擎
- 无 FPGA 板卡时在主机上验证模型编译与精度

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: **A configurable, quantized neural-network accelerator and deployment stack for LiteX FPGA systems.**
> L5: LiteNPU gives you a reusable Migen/LiteX tile engine, an ONNX model compiler, a C inference runtime, and ready-to-ru
> L34: > **Integer-only dataflow:** LiteNPU targets statically quantized ONNX graphs—specifically INT8/UINT8 (QDQ and QLin

## 星数曲线

```mermaid
xychart-beta
    title "tongchen126/LiteNPU 星数(近 6 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 0 --> 100
    line [3, 13, 15, 33, 62, 92]
```

2026-12-16 3 → 2026-12-23 92（+89）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `1d258f2242b1` · [字段定义](../../DATASET.md)*
