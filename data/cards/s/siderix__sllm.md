# siderix/sllm

⭐ 6 · Verilog · GPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/siderix/sllm) · [官网](https://siderix.github.io/sllm/) · 组织维护

**面向 RFSoC 4x2 开发板的 FPGA LLM 推理加速器**

面向 AMD RFSoC 4x2（XCZU48DR）的开源 FPGA LLM 推理加速器，将 W4-g128 量化权重跨 PS/PL 双 DDR4 通道流式读取并直接在 FPGA 上完成解码。仓库提供 Siderix 编译的可复用计算/控制核 Verilog、Vivado 2025.2 构建脚本、XSim 测试台、Hugging Face 权重转换器、部署脚本与交互式终端 UI。支持 Llama 3 8B 等 7 个模型，共享同一 bitstream。模型权重不随仓库分发，需按其自身许可下载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 Llama 3 8B、Mistral 7B/Nemo 12B、Qwen 3 4B/8B、Gemma 4 E2B/E4B 共 7 个模型，共享单一 bitstream
- W4-g128（E6M10）量化权重 + INT8 KV cache，PS/PL 双 DDR4 同时读取
- 提供 Hugging Face 权重转换器、plan 生成与板端驱动脚本
- 预构建 bitstream 可从 Release 页获取，并附 XSim 仿真测试台

## 适用场景

- 在 AMD RFSoC 4x2 开发板上本地运行量化开源大模型推理
- 通过 Hugging Face checkpoint 转换后在 FPGA 上解码生成文本
- 基于仓库 RTL 与 Vivado 脚本自行仿真或重新构建 bitstream

## 场景标签

`模型量化` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L11: **SLLM** (*Siderix LLM*) is an open-source FPGA LLM inference accelerator for the **AMD RFSoC 4x2**, streaming W4-g
> L13: The design separates reusable compute and control cores compiled to Verilog by Siderix from a thin RFSoC 4x2 board 
> L22: - Official Hugging Face checkpoints quantized to W4-g128 (`E6M10` scales) with an INT8 KV cache.

## 星数曲线

```mermaid
xychart-beta
    title "siderix/sllm 星数(近 5 点)"
    x-axis ["2026-12-21", "2026-12-26", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 7
    line [3, 4, 5, 6, 6]
```

2026-12-21 3 → 2027-01-01 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `6292b420312c` · [字段定义](../../DATASET.md)*
