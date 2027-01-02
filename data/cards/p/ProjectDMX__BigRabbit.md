# ProjectDMX/BigRabbit

⭐ 41 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/ProjectDMX/BigRabbit) · [官网](https://projectdmx.github.io/) · 组织维护 · 中文 README

**单张消费级 GPU 并行运行多个 AI agent 的本地推理引擎**

面向本地的 LLM 推理服务引擎：支持在单张 NVIDIA 消费级 GPU 上以动态批处理并行服务多 agent 与并发会话，内置 br monitor 查看吞吐与显存占用；特色是白盒安全层 SafeServe——缓存模型内部探针信号，用注意力追踪工具调用来源，标记的风险操作需用户批准后才执行，并支持自定义探针标记越狱尝试。支持 Windows 11（WSL2）与 Linux 安装脚本，也可从源码构建（需 uv 与 CUDA 构建工具）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 GPU 上多 agent 并发推理，动态 right-sized 批处理
- SafeServe 白盒安全监控：标记工具调用需用户批准，可自定义探针
- 支持 Qwen/GLM 等语言模型与 Wan2.1 视频生成模型，多量化格式
- 提供 Windows PowerShell 脚本与 Linux bash 脚本一键安装

## 适用场景

- 在一块消费级 GPU 上同时驱动多个本地 AI agent
- 运行个人 agent 时对其高风险工具调用进行人工审批
- 本地部署并监控 agent 工作流的吞吐与显存

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L1: BigRabbit — White-Box Serving for Local AI
> L34: BigRabbit lets you monitor your agent’s internal reasoning in real time and gives you the final say on any action i
> L49: BigRabbit delivers **SOTA single-request performance** and uses dynamic right-sized batching to **maximize throughp

## 星数曲线

```mermaid
xychart-beta
    title "ProjectDMX/BigRabbit 星数(近 8 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 18 --> 43
    line [20, 32, 33, 35, 38, 40, 41, 41]
```

2026-12-21 20 → 2027-01-02 41（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `8ef37ef7a6d3` · [字段定义](../../DATASET.md)*
