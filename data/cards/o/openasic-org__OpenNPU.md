# openasic-org/OpenNPU

⭐ 28 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/openasic-org/OpenNPU) · [官网](https://openasic-org.github.io/OpenNPU/) · 组织维护 · 中文 README

**面向科研与开发者的开源 FPGA NPU 硬件栈与编译运行时**

开源通用 FPGA NPU 全栈：提供单 bitstream 硬件 RTL（140/160 MHz 两种频率变体）、零特化编译器（opennpu compile 将 PyTorch nn.Module 与 ONNX 静态图编译为指令流）和 C11 常驻运行时（DMA 零拷贝链接、Seg-MMU 缓存）。无开发板时可经 Verilator 进行 RTL 仿真，有板时部署于 Xilinx ZCU102，README 报告 38 项硅上负载覆盖 13 个模型域，含 YOLOv8n 检测与 1K 超分流水线示例。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- opennpu compile 一条命令编译 PyTorch/ONNX (Opset 14–18) 静态图，无需模型专用 RTL
- 140/160 MHz 双频率 RTL 可零重启热切换，模型 bundle 无需重编译
- 无 FPGA 时可用 Verilator 本地仿真验证
- C11 常驻运行时支持 from_stage 零拷贝多阶段链式执行

## 适用场景

- 在 ZCU102 FPGA 上部署自己的 PyTorch 或 ONNX 模型做推理
- 没有开发板时先在本地用 Verilator 验证模型编译结果
- 运行文生图 + 超分辨率的多阶段生成流水线
- 向公开 Pareto 排行榜提交已验证的板端结果

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L19: **OpenNPU `v1.1.0`** (first-generation OpenNPU v1.0 Wire-ABI hardware stack) is an open-source, single-bitstream ge
> L37: The PyTorch and ONNX frontends lower arbitrary static graphs to a shared IR. The zero-specialization compiler autom
> L44: - **Zero-Specialization PyTorch & ONNX Compiler**: Compile standard PyTorch `nn.Module` or ONNX (Opset 14–18) graph

## 星数曲线

```mermaid
xychart-beta
    title "openasic-org/OpenNPU 星数(近 4 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 9 --> 29
    line [10, 13, 14, 28]
```

2026-12-21 10 → 2026-12-25 28（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `b58623dafb1d` · [字段定义](../../DATASET.md)*
