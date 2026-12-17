# Vxtzq/CrowdGPT

⭐ 671 · HTML · GPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/Vxtzq/CrowdGPT) · [官网](https://www.crowdgpt.net/) · 个人维护

**让志愿者用闲置算力分布式训练 LLM 的开源框架**

CrowdGPT 将 LLM 训练任务分发到参与者的机器上：客户端向协调服务器领取任务并加入硬件兼容的志愿者池，从 Hugging Face 下载当前权重、在本地数据分片上训练，上传权重增量，由服务器在每轮结束时合并为全局模型并发布到 Crowd-v1 仓库。当前模型为 658M 参数 decoder（Qwen3 tokenizer）。客户端不从服务器接收代码，仅接收权重与数据；提供 GUI、Web UI、headless CLI 三种运行方式，支持匿名参与（--anon）与多 GPU。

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

- 联邦式训练流程：领取任务→下载权重→本地训练→上传增量→服务器合并
- 支持 NVIDIA CUDA/AMD ROCm/DirectML/Intel XPU/Apple MPS/CPU 多后端，安装器自动匹配 PyTorch 构建
- 小显存 GPU 可用：放不进 VRAM 的层驻留 RAM 流式读取
- 提供 GUI、Web UI、headless CLI 与 --doctor 环境自检工具

## 适用场景

- 把闲置的 GPU/CPU 捐给协作训练任务
- 在一台服务器上用 headless 模式挂机训练
- 用多张 GPU 各自独立参与不同任务池

## 场景标签

`模型训练` `微调` · 领域:训练与推理

## 证据(README 行号)

> L54: CrowdGPT is a **project for training arbitrary big LLMs** using volunteered compute.
> L62: 1. The client asks the server for a task and is placed in a pool of volunteers with compatible hardware (currently 
> L64: 3. It uploads the weight delta. The server merges the deltas into the global model at the end of the round. Compari

## 星数曲线

```mermaid
xychart-beta
    title "Vxtzq/CrowdGPT 星数(近 23 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 180 --> 703
    line [223, 224, 227, 228, 229, 231, 239, 241, 247, 367, 521, 546, 554, 559, 566, 575, 582, 621, 639, 642, 645, 646, 660]
```

2026-11-18 223 → 2026-12-17 660（+437）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `5dc8cf840fc7` · [字段定义](../../DATASET.md)*
