# ProjectDMX/BigRabbit

⭐ 33 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/ProjectDMX/BigRabbit) · [官网](https://projectdmx.github.io/) · 组织维护 · 中文 README

**单消费级 GPU 并行运行多 AI Agent 的本地推理引擎**

BigRabbit 是面向 Linux x86-64 与 NVIDIA GPU 的本地 LLM 推理引擎，支持在单张消费级 GPU 上以动态批处理并行服务多个 agent 会话；内置白盒安全层（SafeServe），实时监测模型内部信号、缓存探针信号并追踪被提议动作的来源，对被标记的工具调用先请求用户批准，并按可写探针与策略拦截注入/越狱尝试。提供安装脚本与源码构建路径，附带 DSH Web 界面与 br monitor 监控吞吐与显存。限制：要求 CUDA 13 与 Ampere 及更新 GPU，支持模型限于列出的若干 MoE 权重格式。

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

- 单 GPU 并行服务多 agent，含动态 right-sized batching
- SafeServe 白盒安全监控：探针信号缓存、注意力溯源、工具调用审批
- 基于 NoWag-VQ 的自有量化格式（bigrabbit-2bit），与 GGUF 并存
- 提供 DSH Web 聊天界面与 br monitor 吞吐/显存监控

## 适用场景

- 在本地单卡上并行跑多个 AI agent 工作流
- 让个人 agent 执行操作前先经人工审批，降低注入/越狱风险
- 在消费级 GPU 上对比不同量化格式的吞吐与精度

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L1: BigRabbit — White-Box Serving for Local AI
> L23: Linux x86-64 · NVIDIA Ampere or newer · CUDA 13 · Memory guide · Image inputs
> L44: BigRabbit delivers **SOTA single-request performance** and uses dynamic right-sized batching to **maximize throughp

## 星数曲线

```mermaid
xychart-beta
    title "ProjectDMX/BigRabbit 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 19 --> 34
    line [20, 32, 33]
```

2026-12-21 20 → 2026-12-24 33（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `2a00ea9f769e` · [字段定义](../../DATASET.md)*
