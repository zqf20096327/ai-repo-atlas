# yanxi-lin/OpenNPU

⭐ 9 · Python · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/yanxi-lin/OpenNPU) · [官网](https://yanxi-lin.github.io/OpenNPU/) · 组织维护 · 中文 README

**给开发者用的开源 FPGA NPU 加速器及配套编译器与运行时**

开源 FPGA 加速器与软件栈：RTL 部分用 SystemVerilog 编写，配套 PyTorch/ONNX 前端的编译器（图切分、DMA/矩阵/向量三引擎调度、符号验证器）与 C11 常驻运行时（HAL、Linux CMA 驱动、单进程常驻执行）。在 ZCU102 板卡的同一 bitstream 上运行 CNN、LLM、扩散等 12 个真实权重模型，无需改动 RTL 或重新综合；支持无板卡的 Verilator 仿真与 mock 后端，并提供开放的 Pareto 排行榜接收社区提交。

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

- 一套 ZCU102 bitstream 运行 CNN/LLM/扩散等 12 个真实权重模型，无需 RTL 改动
- PyTorch 与 ONNX (Opset 14–18) 一条命令编译，含自动图切分与三引擎重叠调度
- C11 常驻运行时：一次加载权重，多阶段/扩散循环免 Python 冷重载
- 无板卡路径：mock 后端与 Verilator 周期精确仿真

## 适用场景

- 在 ZCU102 上部署自己的 PyTorch/ONNX 模型做推理加速
- 没有 FPGA 板卡时先做编译验证与 RTL 仿真
- 参与开放的 ZCU102 FPGA NPU Pareto 排行榜提交设计

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L10: **OpenNPU v1.0** is an open-source FPGA accelerator and software stack. VIPLAB at Fudan University and StarSilicon 
> L23: - **Zero-Specialization PyTorch & ONNX Compiler**: Compile standard PyTorch `nn.Module` or ONNX (Opset 14–18) graph
> L24: - **Fast Single-Process C11 Resident Runtime**: Unified `libopennpu_hal` hardware abstraction, Linux 40-bit CMA dri

## 星数曲线

```mermaid
xychart-beta
    title "yanxi-lin/OpenNPU 星数(近 3 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 5 --> 10
    line [6, 9, 9]
```

2026-12-18 6 → 2026-12-20 9（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `18625570b180` · [字段定义](../../DATASET.md)*
