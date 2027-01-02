# tongchen126/LiteNPU

⭐ 180 · Python · BSD-2-Clause · 推送 2027-01-01 · [GitHub](https://github.com/tongchen126/LiteNPU) · 个人维护

**给开发者在 FPGA 上部署量化神经网络的开源 NPU 设计**

基于 LiteX 的可配置神经网络加速器与部署栈：固定 tile 引擎（SIMD MAC 阵列、CommandRing、2D TensorDMA）配合 ONNX 编译器与 C99 运行时，支持一次综合比特流后通过编译加载 .pkg.bin 包切换不同量化模型（INT8/UINT8/W4A8）。提供裸机 FPGA SoC、RISC-V Linux、PCIe 主机、Zynq AXI IP 四种部署方式，并含无板模拟与 bit-exact 验证路径。安装需 Python 3.10+、RISC-V GCC、dtc 及厂商 FPGA 工具链（如 Vivado），BSD 2-Clause 许可。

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

- 量化 ONNX 到 FPGA 硅片的端到端栈，模型包切换无需重新综合
- 可选拟合特性块（POINTWISE/SPATIAL2D/TRANSFORMER/LOWBIT）与 CPU 回退
- Python 模拟器、主机 C 运行时、RTL 仿真与硬件间 bit-exact 一致
- 无板 host-only 路径可在无 FPGA 硬件下编译验证模型包

## 适用场景

- 在 FPGA 上部署量化 ONNX 模型做推理加速
- 为 SoC 集成一个可复用的 NPU 加速器 IP
- 没有 FPGA 板卡时先做编译、模拟与验证

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L15: LiteNPU is a configurable neural-network accelerator and deployment stack built on LiteX. It pairs a reusable Migen
> L25: LiteNPU provides the full stack from quantized ONNX to FPGA silicon:

## 星数曲线

```mermaid
xychart-beta
    title "tongchen126/LiteNPU 星数(近 14 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 0 --> 197
    line [3, 13, 15, 33, 62, 92, 112, 113, 114, 124, 138, 166, 180, 180]
```

2026-12-16 3 → 2027-01-02 180（+177）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `04aca6b1b774` · [字段定义](../../DATASET.md)*
