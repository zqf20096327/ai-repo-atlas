# Vxtzq/CrowdGPT

⭐ 671 · HTML · GPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/Vxtzq/CrowdGPT) · [官网](https://www.crowdgpt.net/) · 个人维护

**用志愿者闲置电脑分布式训练语言模型的客户端**

CrowdGPT 在志愿者出借的计算机上训练语言模型 Crowd-v1.6（658M 参数，Qwen3 tokenizer），本仓库是其客户端：桌面应用、无头/浏览器模式、安装器与 Docker 镜像。客户端从协调器（CrowdGPT-Server，独立仓库）领取任务，与硬件匹配的另一志愿者组成池，各自下载当前权重、用相同数据切片与种子训练、分块上传权重增量，由协调器合并发布。客户端不执行协调器下发的代码，更新需维护者密钥签名与哈希校验。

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

- 两两组池对比权重增量的分布式训练协议
- 客户端不执行服务端代码，更新经签名与哈希校验
- 支持 CUDA/ROCm/DirectML/XPU/MPS/CPU 多后端
- 提供桌面、无头、Web 仪表盘与 Docker 运行方式

## 适用场景

- 把闲置 GPU/CPU 机器贡献给协作训练
- 无显示器的服务器上以 headless 模式持续训练
- 多 GPU 机器作为一个客户端参与训练

## 场景标签

`模型训练` `微调` · 领域:训练与推理

## 证据(README 行号)

> L22: CrowdGPT trains a language model on computers lent by volunteers. This repository holds the client: the desktop app
> L26: The client asks the coordinator for a task and joins a pool with another volunteer whose hardware matches. Both dow

## 星数曲线

```mermaid
xychart-beta
    title "Vxtzq/CrowdGPT 星数(近 23 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 180 --> 715
    line [224, 227, 228, 229, 231, 239, 241, 247, 367, 521, 546, 554, 559, 566, 575, 582, 621, 639, 642, 645, 646, 660, 671]
```

2026-11-19 224 → 2026-12-18 671（+447）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `a9dfba85d85e` · [字段定义](../../DATASET.md)*
