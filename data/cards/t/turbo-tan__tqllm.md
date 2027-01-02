# turbo-tan/tqllm

⭐ 239 · C++ · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/turbo-tan/tqllm) · [官网](https://tqllm.com) · 个人维护

**本地 GPU 上的 C++ LLM 推理引擎，提供 OpenAI 兼容 API**

单一 C++ 程序，在自有硬件上运行大型开源模型：支持 NVIDIA（CUDA）、Apple Silicon（Metal）、AMD（Vulkan）与 CPU-only 源码构建。提供 OpenAI 兼容 API、聊天页面与实时监控；自有权重格式与投机解码机制使大模型可在消费级显卡上运行，超出显存的专家权重保留在系统内存中，支持多 GPU 与 MoE。分发方式含安装脚本、brew、pip wheel、Docker 镜像与源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一套程序覆盖 CUDA/Metal/Vulkan/CPU 四类后端
- OpenAI 兼容 API（/v1）与内置聊天页面
- TurboQuant 权重格式与精确投机解码（DFlash2/MTP）
- MoE 专家权重放系统内存、多 GPU 切分（--split layer）

## 适用场景

- 在消费级显卡上本地部署 Qwen、DeepSeek 等开源模型
- 为应用提供本地 OpenAI 兼容推理接口
- 在 Mac/DGX Spark 上运行长上下文文档对话
- 在 8-16GB 显存或 AMD Vulkan 卡上运行量化模型

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L43: tqLLM runs large open models on the hardware you already have: one C++ program for NVIDIA (CUDA), Apple Silicon
> L44: (Metal) and older AMD cards (Vulkan); small dense models also run on the CPU alone. It serves an OpenAI-compatible 

## 星数曲线

```mermaid
xychart-beta
    title "turbo-tan/tqllm 星数(近 13 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 213 --> 241
    line [215, 217, 219, 220, 224, 225, 226, 227, 229, 233, 236, 239, 239]
```

2026-12-18 215 → 2027-01-02 239（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `e22e101cddf5` · [字段定义](../../DATASET.md)*
