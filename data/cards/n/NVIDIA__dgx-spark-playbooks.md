# NVIDIA/dgx-spark-playbooks

⭐ 1,554 · Jupyter Notebook · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/NVIDIA/dgx-spark-playbooks) · 组织维护

**为 DGX Spark 设备提供 AI/ML 工作负载搭建的分步手册集**

NVIDIA 维护的官方手册集合，面向拥有 DGX Spark（Blackwell 架构）设备的用户，提供搭建 AI/ML 工作负载的分步指南，内容涵盖 AI 框架安装配置、优化模型推理、开发环境搭建、设备连接管理、多机分布式组网、LLM 微调与本地部署等。每篇手册包含前置条件、步骤说明、故障排查与示例代码。手册本身不实现模型，属于指南/教程型资源。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖框架安装、推理运行、开发环境与设备管理的分步手册
- 包含多台 DGX Spark 分布式组网与多节点通信（NCCL）指南
- 包含本地 LLM 部署（llama.cpp/vLLM/SGLang/Ollama）与微调（Unsloth/NeMo/LLaMA Factory）手册
- 每篇含前置条件、步骤、故障排查与示例代码

## 适用场景

- 在 DGX Spark 上从零搭建 LLM 本地推理服务
- 按手册配置多台设备的分布式训练/推理环境
- 查找设备远程访问与监控的设置步骤

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L5: Collection of step-by-step playbooks for setting up AI/ML workloads on NVIDIA DGX Spark devices with Blackwell archi
> L9: These playbooks provide detailed instructions for:
> L15: Each playbook includes prerequisites, step-by-step instructions, troubleshooting guidance, and example code.

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/dgx-spark-playbooks 星数(近 24 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 1485 --> 1560
    line [1491, 1492, 1494, 1496, 1500, 1501, 1510, 1511, 1513, 1512, 1511, 1512, 1516, 1519, 1522, 1526, 1529, 1536, 1543, 1545, 1548, 1551, 1553, 1554]
```

2026-11-19 1,491 → 2026-12-18 1,554（+63）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `44871c09c063` · [字段定义](../../DATASET.md)*
