# ProjectDMX/BigRabbit

⭐ 32 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/ProjectDMX/BigRabbit) · [官网](https://projectdmx.github.io/) · 组织维护

**单消费级 GPU 并行运行多 AI agent 的本地推理引擎，内置安全监控**

面向本地 AI agent 场景的推理服务引擎：在单块消费级 NVIDIA GPU 上运行多个模型/agent，提供动态 right-sized batching 与实时吞吐、显存监控（br monitor）。核心安全机制为白盒服务：读取模型内部信号，缓存 probe 信号与 KV 块，用注意力追踪被标记的工具调用来源，SafeServe 在执行前请求用户批准。限制：仅支持 Linux x86-64、Ampere 及更新 NVIDIA GPU、CUDA 13，仅支持清单内三款模型及特定权重格式。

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

- 单消费级 GPU 并行运行多个 AI agent，动态 right-sized batching
- 白盒安全监控：注意力溯源被标记工具调用，执行前请求批准
- SafeServe 降攻击成功率（18.1%→5.0%）且单请求解码开销低于 1.8%
- 基于 NoWag-VQ 的自有量化格式 bigrabbit-2bit

## 适用场景

- 在本地 GPU 上同时跑多个 agent 并控制并发吞吐
- 运行会执行工具调用的个人 agent 时审批高风险操作
- 防御 agent 遭遇 prompt injection 或越狱攻击

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L1: BigRabbit — White-Box Serving for Local AI
> L29: BigRabbit lets you monitor your agent’s internal reasoning in real time and gives you the final say on any action i
> L44: BigRabbit delivers **SOTA single-request performance** and uses dynamic right-sized batching to **maximize throughp

## 星数曲线

```mermaid
xychart-beta
    title "ProjectDMX/BigRabbit 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-23"]
    y-axis "stars" 19 --> 33
    line [20, 32]
```

2026-12-21 20 → 2026-12-23 32（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `393b5150cdb2` · [字段定义](../../DATASET.md)*
