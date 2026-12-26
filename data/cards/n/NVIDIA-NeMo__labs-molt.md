# NVIDIA-NeMo/labs-molt

⭐ 1,445 · Python · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/NVIDIA-NeMo/labs-molt) · [官网](https://nvidia-nemo.github.io/labs-molt/) · 组织维护

**面向研究者的 Hugging Face 原生 agentic RL 训练框架**

NVIDIA NeMo 下的 agentic 强化学习研究框架：以 Ray 编排进程、vLLM 生成 rollout、NeMo AutoModel + FSDP2 训练单一 actor，覆盖 SFT 与 RL 两条训练路径。奖励由用户在 Env 或 ChatAgent 中以 Python 编写，支持多轮工具调用、VLM 环境与 LLM-as-judge；通过 TP/EP/CP 与 Adam CPU offload 扩展到大规模 MoE，支持同卡轮流训练（colocation）。RL 代码约 9.2K 行，推荐以 Docker 容器运行，本地安装需 CUDA 13。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Gymnasium 对齐的 Env.step()/ChatAgent.run() 接口，奖励为任意 Python 代码
- Ray + vLLM + NeMo AutoModel/FSDP2 的全异步 rollout-训练流水线
- TP/EP/CP 并行与 colocation 模式，同一入口覆盖 4B 到 753B MoE
- 单检查点目录同时供 vLLM 与训练器使用，无需权重转换

## 适用场景

- 为多轮工具调用 agent 训练做 RL/RLHF 实验
- 在单机 4B 到多节点 753B MoE 上沿用同一套训练脚本
- 用自写 Python 奖励函数（grader、LLM judge）做 RLVR 研究

## 场景标签

`强化学习` `微调` · 领域:训练与推理

## 证据(README 行号)

> L3: **A Hugging Face-native, minimal, and scalable framework for agentic RL research.**
> L38: Molt is **agentic-first**, **Hugging Face-native**, **minimal**, and **scalable**. The agent is the
> L40: multi-turn tool loop, a VLM environment, or an LLM judge. Three components do the rest. **Ray**

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA-NeMo/labs-molt 星数(近 20 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 1404 --> 1448
    line [1407, 1409, 1411, 1412, 1414, 1416, 1419, 1420, 1421, 1425, 1428, 1432, 1435, 1436, 1437, 1440, 1442, 1441, 1443, 1445]
```

2026-11-27 1,407 → 2026-12-26 1,445（+38）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `45f6ebbe428b` · [字段定义](../../DATASET.md)*
