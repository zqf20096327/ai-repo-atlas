# NVIDIA-NeMo/labs-molt

⭐ 1,454 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/NVIDIA-NeMo/labs-molt) · [官网](https://nvidia-nemo.github.io/labs-molt/) · 组织维护

**面向研究者的 agentic RL 训练框架：Hugging Face 原生、可扩展**

Molt 是 NVIDIA NeMo 下的 agentic 强化学习研究框架，RL 路径约 9.2K 行。以 Ray 编排进程、vLLM 生成 rollout、NeMo AutoModel+FSDP2 训练单一 actor；模型保持 HF 布局的普通 PyTorch 模块，同一 checkpoint 目录同时供 vLLM 与训练器使用。支持 Env/ChatAgent 的 Python 奖励、多轮工具调用、VLM 环境与 LLM-as-judge。通过 TP/EP/CP 与 Adam CPU offload 扩展至 1T 级 MoE，并支持 colocated 训练以减半 GPU 需求。需 CUDA 13 环境，PyPI 包非受支持安装路径。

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

- Gymnasium 对齐的 agent API（Env.step()/ChatAgent.run()）覆盖 grader、多轮工具、VLM 环境
- Ray+vLLM+AutoModel/FSDP2 的全异步运行时，rollout、训练与权重同步重叠
- TP/EP/CP 单旗标扩展，同入口点训练 4B 至 753B+ MoE 模型
- colocated 模式下 vLLM 与训练器共享 GPU，配合 sleep mode 零显存让出

## 适用场景

- 对 LLM/VLM 做多轮 agentic RL（RLHF/RLVR）训练实验
- 在自有 Python 环境中定义奖励（grader、工具循环、LLM 评审）做策略优化
- 从 4B 单节点实验扩展到大规模 MoE actor 的 Slurm 集群训练
- 阅读和修改每一步梯度计算的 RL 框架源码

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L3: **A Hugging Face-native, minimal, and scalable framework for agentic RL research.**
> L40: multi-turn tool loop, a VLM environment, or an LLM judge. Three components do the rest. **Ray**
> L78: |🤖 **Agentic-first**|One Gymnasium-aligned API, `Env.step()` or `ChatAgent.run()`, covers graders, multi-turn tools

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA-NeMo/labs-molt 星数(近 20 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 1408 --> 1458
    line [1412, 1414, 1416, 1419, 1420, 1421, 1425, 1428, 1432, 1435, 1436, 1437, 1440, 1442, 1441, 1443, 1445, 1446, 1453, 1454]
```

2026-12-02 1,412 → 2026-12-31 1,454（+42）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `7b1a558019a3` · [字段定义](../../DATASET.md)*
