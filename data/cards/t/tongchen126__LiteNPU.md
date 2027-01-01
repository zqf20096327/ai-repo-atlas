# tongchen126/LiteNPU

⭐ 180 · Python · BSD-2-Clause · 推送 2026-12-31 · [GitHub](https://github.com/tongchen126/LiteNPU) · 个人维护

**开源端到端 NPU 设计：量化模型编译部署到 FPGA 加速器**

基于 LiteX 构建的可配置神经网络加速器与部署栈，由 Migen/LiteX tile 引擎、ONNX 编译器和 C99 运行时组成；一次综合 FPGA 比特流后，可通过编译加载 .pkg.bin 模型包切换不同量化模型（INT8/UINT8/W4A8）。提供裸机 FPGA、RISC-V Linux、PCIe 主机、Zynq 等部署方式，无板卡时可用 Python 模拟器与 mock 后端做位精确验证。面向 FPGA/嵌入式推理开发与研究者。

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

- 一次综合比特流，秒级换载量化模型包（v6 .pkg.bin）
- 静态量化 ONNX 编译支持 INT8/UINT8（QDQ/QLinear）与 W4A8
- GoldenTileEmulator、mock://、RTL 仿真与硬件结果位精确一致
- 提供 AGENTS.md 使项目可被 AI agent 操作

## 适用场景

- 在 FPGA 上部署量化神经网络的端到端推理
- 无板卡时先在模拟器/mock 后端验证模型包
- 通过 add_litenpu 将 NPU 集成到自定义 LiteX SoC

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L15: LiteNPU is a configurable neural-network accelerator and deployment stack built on LiteX. It pairs a reusable Migen
> L29: - **Integer-only quantized dataflow:** Statically quantized ONNX graphs — `INT8`/`UINT8` (QDQ / QLinear) and `W4A8`
> L59: LiteNPU requires Python 3.10+, standard build tools, RISC-V GCC (for BIOS/firmware), and `dtc` (for Linux device tr

## 星数曲线

```mermaid
xychart-beta
    title "tongchen126/LiteNPU 星数(近 14 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 0 --> 197
    line [3, 13, 15, 33, 62, 92, 112, 113, 114, 124, 138, 166, 180, 180]
```

2026-12-16 3 → 2027-01-01 180（+177）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `2df80012bc14` · [字段定义](../../DATASET.md)*
