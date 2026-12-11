# Vxtzq/CrowdGPT

⭐ 582 · HTML · GPL-3.0 · 推送 2026-12-08 · [GitHub](https://github.com/Vxtzq/CrowdGPT) · [官网](https://www.crowdgpt.net/) · 个人维护

**用志愿者闲置算力分布式训练 LLM 的开源框架**

CrowdGPT 把大模型训练任务分发给参与者的机器而非数据中心：客户端向协调服务器请求任务并进入硬件兼容的志愿者池，从 Hugging Face 下载当前权重，在自己分到的数据分片上训练，上传权重增量，由服务器在每轮结束时合并进全局模型并发布。当前模型 Crowd-v1 为 658M 参数解码器（24 层、2048-token 上下文、Qwen3 tokenizer）。客户端不执行服务器下发的代码，仅接收权重与数据；训练无需付费与 API key，支持匿名参与（--anon）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 分布式训练：志愿者池分片训练 + 服务器合并权重增量
- 多后端支持：NVIDIA CUDA、AMD ROCm/DirectML、Intel XPU、Apple MPS、CPU
- 安装器自动检测硬件并匹配 PyTorch 构建，显存不足的层可在 RAM 中流式处理
- 单机多 GPU 可启动多个 headless 进程，每个 GPU 计为独立客户端

## 适用场景

- 贡献闲置 GPU/CPU 算力参与协作式模型训练
- 在无数据中心与付费 API 的条件下参与 LLM 训练
- 用 --headless 模式在服务器或 SSH 环境挂机训练

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L53: CrowdGPT is a **project for training arbitrary big LLMs** using volunteered compute.
> L61: 1. The client asks the server for a task and is placed in a pool of volunteers with compatible hardware (currently 
> L70: |Hardware|Backend|Notes|

## 星数曲线

```mermaid
xychart-beta
    title "Vxtzq/CrowdGPT 星数(近 23 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 153 --> 621
    line [192, 194, 200, 211, 220, 223, 224, 227, 228, 229, 231, 239, 241, 247, 367, 521, 546, 554, 559, 566, 575, 582, 582]
```

2026-11-12 192 → 2026-12-11 582（+390）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `9ebb7a7b92a4` · [字段定义](../../DATASET.md)*
