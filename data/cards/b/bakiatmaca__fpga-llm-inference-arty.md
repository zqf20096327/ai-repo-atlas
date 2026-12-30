# bakiatmaca/fpga-llm-inference-arty

⭐ 33 · VHDL · MIT · 推送 2026-12-22 · [GitHub](https://github.com/bakiatmaca/fpga-llm-inference-arty) · 个人维护

**在无硬核 CPU 的 FPGA 上运行 LLM 推理的运行时**

面向 Digilent Arty A7-100T 开发板的 LLM 推理运行时：MicroBlaze V 软核承担 RMSNorm、RoPE、tokenizer、chat loop 等操作，矩阵向量乘、SwiGLU、attention + softmax 等计算卸载到 Vitis HLS 加速器 IP。工作流程包括：烧录预编译比特流、将模型转换为 LQF 格式、通过以太网加载模型到 DDR3、从 UART 终端运行推理。支持 int8/int4 对称量化（每组 32 个权重一个 float32 scale），实测 stories15M 模型约 53 token/s、SmolLM2-135M-Instruct 约 5.2 token/s。验证环节提供 Python 参考运行时，与 llama2.c 和 Hugging Face transformers 比对。限制：仅贪婪解码、上下文长度 256/1536 token、每次上电需重新加载模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MicroBlaze V 软核与 Vitis HLS 硬件加速器的软硬分工架构
- int8/int4 对称分组量化（stories15M 约 53 token/s）
- 预编译比特流、模型导出与以太网加载工具链（export_lqf.py / eth_load.py）
- Python 参考运行时用于 bit-exact 验证与 KL 散度比对

## 适用场景

- 在资源受限 FPGA 上部署小型语言模型推理
- 验证软核+硬件加速器协同计算的位精确性
- 研究 LLM 推理在无硬核 CPU 嵌入式平台的性能表现

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L1: # LLM Inference with a Softcore on a Constrained FPGA
> L3: LLM inference runtime for the Digilent Arty A7-100T, an Artix-7 board with no hard CPU. The runtime runs on a MicroB
> L15: |SmolLM2-135M-Instruct|int8|193.9 ms/token (~5.2 token/s)|on-board tokenizer, multi-turn chat (ChatML)|

## 星数曲线

```mermaid
xychart-beta
    title "bakiatmaca/fpga-llm-inference-arty 星数(近 4 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 25 --> 34
    line [26, 32, 33, 33]
```

2026-12-26 26 → 2026-12-30 33（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `6ed678e615dc` · [字段定义](../../DATASET.md)*
