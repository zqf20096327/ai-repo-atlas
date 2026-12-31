# NVIDIA-NeMo/labs-molt

⭐ 1,454 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/NVIDIA-NeMo/labs-molt) · [官网](https://nvidia-nemo.github.io/labs-molt/) · 组织维护

**面向研究者的 Hugging Face 原生智能体 RL 训练框架**

NVIDIA NeMo 下属的智能体强化学习研究框架，RL 路径约 9.2K 行代码。以 Ray 负责进程编排与异步队列，vLLM 生成 rollout，NeMo AutoModel + FSDP2 训练单个 actor；模型保持 Hugging Face 布局的普通 PyTorch 模块，同一 checkpoint 目录供 vLLM 与训练器共用，无需权重转换。奖励由用户在 Env 或 ChatAgent 中以 Python 编写，支持多轮工具调用、VLM 环境与 LLM-as-judge。面向 RLHF/RLVR 研究者，提供 SFT 与 RL 训练入口。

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

- Ray + vLLM + NeMo AutoModel 的全异步智能体 RL 运行时
- Hugging Face 原生 checkpoint，vLLM 与训练器共用同一目录，无权重转换
- TP/EP/CP 并行与 Adam CPU offload，README 称可扩展至 1T 级 MoE
- 共置训练模式使 vLLM 与训练器分时使用同一组 GPU

## 适用场景

- 为多轮工具调用或 VLM 环境编写自定义奖励函数并训练模型
- 在单节点到多节点环境复用同一套 RL 训练入口
- 对已发布的 Hugging Face 模型做 SFT 后继续 RL 训练

## 场景标签

`强化学习` `微调` · 领域:训练与推理

## 证据(README 行号)

> L3: **A Hugging Face-native, minimal, and scalable framework for agentic RL research.**
> L38: Molt is **agentic-first**, **Hugging Face-native**, **minimal**, and **scalable**. The agent is the
> L40: multi-turn tool loop, a VLM environment, or an LLM judge. Three components do the rest. **Ray**
> L167: The RL ecosystem optimizes for breadth. Molt optimizes for **agentic research velocity at scale**:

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `52bcd5475857` · [字段定义](../../DATASET.md)*
