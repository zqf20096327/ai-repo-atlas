# runmyai/tokenwing

⭐ 124 · C++ · MIT · 推送 2026-12-26 · [GitHub](https://github.com/runmyai/tokenwing) · [官网](https://runmyai.org/tokenwing) · 组织维护

**在本地 PC 上以 NVMe 流式加载超大 MoE 模型的推理引擎**

基于 llama.cpp 构建的本地推理引擎，通过预测性预取将 MoE 模型的路由专家从 SSD 流式读入内存，使超出内存容量的模型可运行；内存不再构成规模上限，但受 SSD 读取速度、每 token 激活参数与内存带宽约束。提供 autotuner 测量机器并输出推荐参数，附带 llama-server 启动 OpenAI 兼容 API，README 列出 4 个受支持模型及量化文件来源，另有图形化配套产品 Run My AI。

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

- 从 NVMe 预测性预取 MoE 路由专家，模型可大于内存
- 基于 llama.cpp 构建，启动 OpenAI 兼容 API 服务
- autotuner 测量本机并输出 recommended_args 参数
- 给出具体示例：124B 模型 MXFP4（70 GB）在 12 GB 显卡笔记本上运行

## 适用场景

- 在没有大显存的消费级 PC 上运行超大 MoE 模型
- 通过 OpenAI 兼容 API 在本地接入其他应用
- 按 autotuner 输出为本机调参启动模型服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L18: TokenWing is the engine inside Run My AI. It streams the routed experts of MoE models from NVMe, so models far larg
> L51: ./llama-server -m MODEL.gguf -c 65536 --moe-stream model

## 星数曲线

```mermaid
xychart-beta
    title "runmyai/tokenwing 星数(近 5 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 122 --> 125
    line [123, 124, 123, 124, 124]
```

2026-12-26 123 → 2027-01-01 124（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `9d70e6f39209` · [字段定义](../../DATASET.md)*
