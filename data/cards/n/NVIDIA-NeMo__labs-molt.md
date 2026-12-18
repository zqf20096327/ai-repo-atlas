# NVIDIA-NeMo/labs-molt

⭐ 1,432 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/NVIDIA-NeMo/labs-molt) · [官网](https://nvidia-nemo.github.io/labs-molt/) · 组织维护

**面向研究者的 Hugging Face 原生多轮智能体 RL 训练框架**

NVIDIA NeMo 旗下的开源 RL 研究框架，RL 路径约 9.2K 行代码。核心组件为 Ray 负责进程编排、vLLM 生成 rollout、NeMo AutoModel + FSDP2 训练单一 actor；模型保持 PyTorch/HF 布局，一份 checkpoint 同时服务推理与训练。支持 TP/EP/CP 并行、全异步训练、共置模式（vLLM 与训练器分时复用 GPU）、多轮工具调用与 VLM 环境，奖励以 Python 编写。提供 Docker 镜像与本地 pip 安装，要求 CUDA 13。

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

- Ray + vLLM + NeMo AutoModel 的全异步 agentic RL 栈
- Hugging Face 原生布局，checkpoint 无需转换即可双端使用
- TP/EP/CP 并行支持，最高验证到 1T 级 MoE
- 奖励即 Python：grader、多轮工具循环、VLM 环境、LLM judge

## 适用场景

- 对多轮工具调用 agent 做 RLVR 训练研究
- 在单节点上调试后扩展到大规模 MoE 训练
- 用自定义 Python 环境与奖励函数做 RL 实验

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L3: **A Hugging Face-native, minimal, and scalable framework for agentic RL research.**
> L40: multi-turn tool loop, a VLM environment, or an LLM judge. Three components do the rest. **Ray**
> L41: places the processes and runs the async queues, **vLLM** generates the rollouts, and **NeMo

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA-NeMo/labs-molt 星数(近 20 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-18"]
    y-axis "stars" 1354 --> 1439
    line [1361, 1379, 1390, 1397, 1401, 1404, 1406, 1407, 1409, 1411, 1412, 1414, 1416, 1419, 1420, 1421, 1425, 1428, 1432, 1432]
```

2026-11-19 1,361 → 2026-12-18 1,432（+71）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `154081e8c46a` · [字段定义](../../DATASET.md)*
