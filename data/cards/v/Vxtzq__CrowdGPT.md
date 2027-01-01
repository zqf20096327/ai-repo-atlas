# Vxtzq/CrowdGPT

⭐ 713 · Python · GPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/Vxtzq/CrowdGPT) · [官网](https://www.crowdgpt.net/) · 个人维护

**用志愿者闲置电脑协作训练语言模型的分布式客户端**

CrowdGPT 在志愿者出借的计算机上协同训练语言模型：本仓库是客户端，包含桌面应用、headless 与浏览器模式、安装器与 Docker 镜像。客户端向协调服务器领取任务，与速度相近的伙伴各自下载 Crowd-v1.7 权重（约 1.01B 参数）、在数据集同一分片上训练并分块上传权重增量，由服务器合并发布。客户端不执行服务器下发的代码，仅接收权重与数据；更新需维护者密钥签名校验。支持 NVIDIA/AMD/Intel Arc/Apple Silicon/CPU 后端，提供 Flash（Rust/Burn 轻量版）与 Full（PyTorch）两种安装。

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

- 双志愿者配对训练、增量合并的协作训练机制
- 支持 CUDA/ROCm/DirectML/XPU/MPS/CPU 多种后端
- 客户端不运行协调方代码，更新经密钥签名与哈希校验
- 本地离线回合模拟（crowdgpt-offline-round）用于无网络测试

## 适用场景

- 把闲置 GPU/CPU 算力贡献给协作语言模型训练
- 在无显示器服务器上以 headless 模式长期挂机训练
- 用 Docker 在 NVIDIA/AMD/Intel 机器上部署客户端

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L22: CrowdGPT trains a language model on computers lent by volunteers. This repository holds the client: the desktop app
> L26: The client asks the coordinator for a task and joins a pool with another volunteer whose machine trains at a simila
> L45: |NVIDIA|CUDA|GTX 10xx and older get the cu126 build; the installer picks it from the card's compute capability|

## 星数曲线

```mermaid
xychart-beta
    title "Vxtzq/CrowdGPT 星数(近 24 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 502 --> 732
    line [521, 546, 554, 559, 566, 575, 582, 621, 639, 642, 645, 646, 660, 671, 674, 678, 683, 684, 688, 692, 697, 699, 703, 713]
```

2026-12-03 521 → 2027-01-01 713（+192）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `125cc17a4fa2` · [字段定义](../../DATASET.md)*
