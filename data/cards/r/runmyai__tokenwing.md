# runmyai/tokenwing

⭐ 124 · C++ · MIT · 推送 2026-12-26 · [GitHub](https://github.com/runmyai/tokenwing) · [官网](https://runmyai.org/tokenwing) · 组织维护

**在本地 PC 从 SSD 流式运行超大 MoE 模型的推理引擎**

基于 llama.cpp 构建的本地推理引擎，通过预测性预取将 MoE 模型的路由专家从 NVMe 流式读入内存，使总参数量超过内存容量的模型也能以可用速度运行。工作流程为：下载 GGUF 模型到 SSD，运行 autotuner 测量硬件并输出推荐参数，再以 --moe-stream 参数启动 llama-server，在 localhost:8080 提供聊天界面，并兼容 OpenAI 格式 API 的应用。附带 Run My AI 图形化安装器。限制：仍需足够的内存带宽，专家进入 VRAM/RAM 后的性能仍在改进中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 预测性预取：按 token 需要从 SSD 流式载入 MoE 路由专家
- 内存不再是硬上限，受活跃参数量、SSD 读取速度与预取准确性制约
- autotuner 测量硬件后输出 recommended_args 启动参数
- 提供 OpenAI 兼容 API 的本地 llama-server

## 适用场景

- 在 12GB 显存/32GB 内存的笔记本上运行 70GB 量级的 MoE 模型
- 本地隐私环境下运行超过内存容量的 LLM
- 为兼容 OpenAI API 的应用提供本地推理后端

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L18: TokenWing is the engine inside Run My AI. It streams the routed experts of MoE models from NVMe, so models far larg
> L51: ./llama-server -m MODEL.gguf -c 65536 --moe-stream model

## 星数曲线

```mermaid
xychart-beta
    title "runmyai/tokenwing 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-27"]
    y-axis "stars" 122 --> 125
    line [123, 124]
```

2026-12-26 123 → 2026-12-27 124（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `76a7f2a75730` · [字段定义](../../DATASET.md)*
