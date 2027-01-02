# openasic-org/OpenNPU

⭐ 144 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/openasic-org/OpenNPU) · [官网](https://openasic-org.github.io/OpenNPU/) · 组织维护 · 中文 README

**给开发者在 FPGA 上部署运行 PyTorch/ONNX 模型的开源 NPU 栈**

开源通用 FPGA NPU 硬件栈，含单比特流通用硬件、零特化编译器与 C11 常驻运行时。PyTorch/ONNX 前端将静态计算图编译为共享 IR，编译器自动切分多阶段图并调度 DMA/矩阵/向量操作，指令流经符号内存校验器验证；提供 Verilator RTL 本地仿真（无需 FPGA 板卡）与 Xilinx ZCU102 板级部署路径，支持 140/160 MHz 双频比特流热切换，附带 38 个硅上验证工作负载与基准收据。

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

- 单比特流运行多模型，无模型专用 RTL
- opennpu compile 一条命令编译 PyTorch/ONNX（Opset 14–18）静态图
- Verilator 本地仿真与验证无需 FPGA 板卡
- C11 常驻运行时提供零拷贝链式调度与 Seg-MMU 多上下文缓存

## 适用场景

- 在 ZCU102 FPGA 板上部署自有 PyTorch/ONNX 模型做推理
- 无板卡时用 Verilator 仿真验证模型在 NPU 上的执行
- 对比 140/160 MHz 双频比特流的性能与功耗
- 向开源 Pareto 排行榜提交已验证的板级结果

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L21: **OpenNPU `v1.1.0`** (first-generation OpenNPU v1.0 Wire-ABI hardware stack) is an open-source, single-bitstream ge
> L39: The PyTorch and ONNX frontends lower arbitrary static graphs to a shared IR. The zero-specialization compiler autom
> L46: - **Zero-Specialization PyTorch & ONNX Compiler**: Compile standard PyTorch `nn.Module` or ONNX (Opset 14–18) graph
> L47: - **PL-First Single-Process C11 Resident Runtime**: Unified `libopennpu_hal`, Linux 5.15+ 40-bit CMA driver (`openn

## 星数曲线

```mermaid
xychart-beta
    title "openasic-org/OpenNPU 星数(近 11 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 156
    line [10, 13, 14, 28, 46, 64, 70, 129, 137, 143, 143]
```

2026-12-21 10 → 2027-01-02 143（+133）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `ca94a7b71401` · [字段定义](../../DATASET.md)*
