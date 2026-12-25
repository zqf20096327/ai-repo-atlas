# Vxtzq/CrowdGPT

⭐ 692 · HTML · GPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/Vxtzq/CrowdGPT) · [官网](https://www.crowdgpt.net/) · 个人维护

**志愿者闲置电脑协同训练语言模型的客户端**

CrowdGPT 在志愿者出借的计算机上协同训练语言模型，本仓库是其客户端：桌面应用、无头模式、浏览器模式、安装器与 Docker 镜像。客户端从协调器（CrowdGPT-Server，独立仓库）领取任务，与硬件匹配的另一名志愿者组成池，各自从 Hugging Face 下载 Crowd-v1.7 当前权重、以相同种子与步数在数据切片上训练并分块上传权重增量，由协调器合并发布。安装器提供 Full（PyTorch，约 6 GB）与 Flash（Rust Burn，<1 GB）两种模式，更新需维护者密钥签名。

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

- 两名硬件匹配志愿者同种子同切片训练、上传权重增量由协调器合并
- 支持 NVIDIA/AMD/Intel Arc/Apple Silicon/CPU 多后端（CUDA/ROCm/DirectML/XPU/MPS）
- 客户端不执行协调器下发的代码，更新需维护者密钥签名与哈希校验
- 提供 CPU/NVIDIA/AMD/Intel 多种 Docker 镜像与离线完整回合自测命令

## 适用场景

- 把自己的 GPU/CPU 闲置算力贡献给协同训练
- 在无显示器的服务器上以无头模式常驻训练
- 本地离线跑一遍完整训练回合做开发调试

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L22: CrowdGPT trains a language model on computers lent by volunteers. This repository holds the client: the desktop app
> L26: The client asks the coordinator for a task and joins a pool with another volunteer whose hardware matches. Both dow

## 星数曲线

```mermaid
xychart-beta
    title "Vxtzq/CrowdGPT 星数(近 25 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25"]
    y-axis "stars" 185 --> 738
    line [231, 239, 241, 247, 367, 521, 546, 554, 559, 566, 575, 582, 621, 639, 642, 645, 646, 660, 671, 674, 678, 683, 684, 688, 692]
```

2026-11-26 231 → 2026-12-25 692（+461）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `5e9660fece59` · [字段定义](../../DATASET.md)*
