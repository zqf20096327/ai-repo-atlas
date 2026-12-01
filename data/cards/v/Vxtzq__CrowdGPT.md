# Vxtzq/CrowdGPT

⭐ 247 · HTML · GPL-3.0 · 推送 2026-11-29 · [GitHub](https://github.com/Vxtzq/CrowdGPT) · [官网](https://www.crowdgpt.net/) · 个人维护

**用志愿者闲置算力分布式训练大语言模型的开源框架**

将 LLM 训练任务分发给参与机器：客户端向协调服务器领取任务，组成 3 人池，下载 Hugging Face 上的权重并在本地数据分片上训练，上传权重增量，服务器剔除异常值后合并发布。提供 5 种训练范式（backprop/solo/relora/dust/mosaic）、稀疏与低秩压缩上传、多 token 预测等可选项，默认行为与 v1 一致。提供桌面窗口、headless、Web dashboard 三种运行方式，含 --doctor 环境诊断。无需 API key 或付费。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨 NVIDIA/AMD/Intel/Apple Silicon/CPU 的多后端支持，安装器自动匹配 PyTorch 构建
- 5 种训练范式与带宽压缩开关（Engram rows、sparse/1-bit delta codec）
- 服务器端按池比对增量、剔除异常值的外部目标交叉校验与 objectiveGate 机制
- 提供 --doctor 只读环境检查与 headless/Web 桌面多种运行形态

## 适用场景

- 贡献本地 GPU/CPU 算力参与集体训练一个开源 LLM
- 自建协调服务器预演（dry-run）一轮联邦训练
- 在无数据中心条件下以低成本参与 LLM 训练实验

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L116: CrowdGPT is a **project for training arbitrary big LLMs** using volunteered compute.
> L124: 1. The client asks the server for a task and is placed in a pool of 3 volunteers with compatible hardware.

## 星数曲线

```mermaid
xychart-beta
    title "Vxtzq/CrowdGPT 星数(近 24 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-01"]
    y-axis "stars" 37 --> 266
    line [119, 121, 127, 131, 158, 56, 181, 187, 190, 192, 194, 200, 211, 220, 223, 224, 227, 228, 229, 231, 239, 241, 247, 247]
```

2026-10-29 119 → 2026-12-01 247（+128）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `848060a0ca4c` · [字段定义](../../DATASET.md)*
