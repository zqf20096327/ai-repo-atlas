# Vxtzq/CrowdGPT

⭐ 703 · Python · GPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/Vxtzq/CrowdGPT) · [官网](https://www.crowdgpt.net/) · 个人维护

**用志愿者电脑分布式训练语言模型的客户端**

CrowdGPT 在志愿者出借的计算机上训练语言模型 Crowd-v1.7（约 1.01B 参数），本仓库是其客户端：桌面应用、headless 与浏览器模式、安装器与 Docker 镜像。客户端向协调服务器领取任务，与硬件匹配的另一志愿者组队，各自对同一数据切片以相同种子训练并分块上传权重增量，服务器合并后发布新权重。客户端不运行服务器下发的代码，更新需通过维护者密钥签名校验。支持 NVIDIA/AMD/Intel Arc/Apple Silicon/CPU 后端，提供 Flash（Rust Burn）与 Full（PyTorch）两种安装。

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

- 两名志愿者配对训练同一数据切片并上传权重增量，由服务器合并
- 支持 CUDA/ROCm/DirectML/XPU/MPS/CPU 多后端，并提供 Docker 镜像
- 客户端更新经维护者密钥签名与文件哈希校验
- 另有 Rust Burn 编写的实验性 Flash 训练器（Linux x86_64）

## 适用场景

- 把闲置 GPU/CPU 电脑接入分布式模型训练
- 无人值守服务器上以 headless 或 Docker 方式持续贡献算力
- 离线在本地跑通完整训练回合做开发测试

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L22: CrowdGPT trains a language model on computers lent by volunteers. This repository holds the client: the desktop app
> L26: The client asks the coordinator for a task and joins a pool with another volunteer whose hardware matches. Both dow

## 星数曲线

```mermaid
xychart-beta
    title "Vxtzq/CrowdGPT 星数(近 25 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 334 --> 736
    line [367, 521, 546, 554, 559, 566, 575, 582, 621, 639, 642, 645, 646, 660, 671, 674, 678, 683, 684, 688, 692, 697, 699, 703, 703]
```

2026-12-02 367 → 2026-12-31 703（+336）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `65f059d25577` · [字段定义](../../DATASET.md)*
