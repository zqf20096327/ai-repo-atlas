# Vxtzq/CrowdGPT

⭐ 660 · HTML · GPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/Vxtzq/CrowdGPT) · [官网](https://www.crowdgpt.net/) · 个人维护

**用志愿者闲置算力分布式训练大模型的框架**

CrowdGPT 是一个不依赖数据中心的协作式 LLM 训练框架：客户端向协调服务器领取任务，按硬件匹配进志愿者池，从 Hugging Face 下载权重并在数据分片上训练，上传权重增量由服务器在轮次结束时合并，产出的模型发布至 Crowd-v1 仓库。当前模型为 658M 参数 decoder（Qwen3 tokenizer）。客户端不执行服务器下发代码，只接收权重与数据；安装器自动检测硬件并匹配 PyTorch 构建，小显存 GPU 可将放不下的层流式载入内存。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨志愿者机器的分布式训练：任务分片→权重增量上传→服务器合并
- 支持 NVIDIA CUDA、AMD ROCm/DirectML、Intel XPU、Apple MPS 与纯 CPU 后端
- 提供 GUI 客户端、headless CLI、Web 仪表盘与 Docker 镜像多种运行方式
- 多 GPU 单机协作与逐卡独立客户端两种模式

## 适用场景

- 贡献闲置 GPU/CPU 参与社区协作式大模型训练
- 在无数据中心或预算为零的条件下参与训练运行
- 用 --doctor 做只读环境诊断后上报训练问题

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L54: CrowdGPT is a **project for training arbitrary big LLMs** using volunteered compute.
> L62: 1. The client asks the server for a task and is placed in a pool of volunteers with compatible hardware (currently 
> L63: 2. It downloads the current weights from Hugging Face and trains on its shard of the dataset. All members of a pool

## 星数曲线

```mermaid
xychart-beta
    title "Vxtzq/CrowdGPT 星数(近 23 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 178 --> 688
    line [220, 223, 224, 227, 228, 229, 231, 239, 241, 247, 367, 521, 546, 554, 559, 566, 575, 582, 621, 639, 642, 645, 646]
```

2026-11-17 220 → 2026-12-16 646（+426）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `616c9c1930ff` · [字段定义](../../DATASET.md)*
