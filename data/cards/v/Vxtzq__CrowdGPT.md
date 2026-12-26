# Vxtzq/CrowdGPT

⭐ 697 · HTML · GPL-3.0 · 推送 2026-12-26 · [GitHub](https://github.com/Vxtzq/CrowdGPT) · [官网](https://www.crowdgpt.net/) · 个人维护

**志愿者出借电脑联合训练语言模型的客户端**

CrowdGPT 在志愿者出借的计算机上协同训练语言模型 Crowd-v1.7（约 1.01B 参数），本仓库是其客户端：桌面应用、headless 与浏览器模式、安装器及 Docker 镜像。客户端向协调器（CrowdGPT-Server）领取任务，与硬件匹配的另一志愿者组成池，双方从 Hugging Face 下载同一份权重、在相同数据切片与种子上训练，分块上传权重增量，由协调器合并并发布新权重。客户端不执行协调器下发的代码，更新经维护者密钥签名校验。提供 Flash（Rust/Burn，<1GB）与 Full（PyTorch，约 6GB）两种安装。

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

- 两名志愿者成对训练同一数据切片并上传权重增量，由协调器合并
- 支持 NVIDIA/AMD/Intel Arc/Apple Silicon/CPU 多后端，多 GPU 与低显存流式加载
- 更新仅接受维护者密钥签名的 release，客户端不执行协调器下发的代码
- 提供离线回放（--offline-round）与 --doctor 安装修复诊断

## 适用场景

- 把闲置的 GPU/CPU 电脑贡献给社区模型训练
- 无显示器的机器上以 headless 模式挂机训练
- 在浏览器中通过 SENECA Lab 运行速度与基准测试

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L22: CrowdGPT trains a language model on computers lent by volunteers. This repository holds the client: the desktop app
> L26: The client asks the coordinator for a task and joins a pool with another volunteer whose hardware matches. Both dow

## 星数曲线

```mermaid
xychart-beta
    title "Vxtzq/CrowdGPT 星数(近 25 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 194 --> 737
    line [239, 241, 247, 367, 521, 546, 554, 559, 566, 575, 582, 621, 639, 642, 645, 646, 660, 671, 674, 678, 683, 684, 688, 692, 692]
```

2026-11-27 239 → 2026-12-26 692（+453）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `0bc255cb4711` · [字段定义](../../DATASET.md)*
