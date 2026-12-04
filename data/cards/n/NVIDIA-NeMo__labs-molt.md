# NVIDIA-NeMo/labs-molt

⭐ 1,416 · Python · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/NVIDIA-NeMo/labs-molt) · [官网](https://nvidia-nemo.github.io/labs-molt/) · 组织维护

**面向研究者的 Hugging Face 原生 agentic RL 训练框架**

Molt 是一个用于 agentic 强化学习研究的训练框架：以 Ray 调度进程、vLLM 生成 rollout、NeMo AutoModel + FSDP2 训练单一 actor，奖励由用户以 Python 编写的 Env 或 ChatAgent 定义，支持多轮工具调用、VLM 环境与 LLM-as-judge。模型保持 Hugging Face 布局的普通 PyTorch 模块，检查点目录同时供 vLLM 与训练器使用，无需权重转换。RL 代码约 9.2K 行，通过 TP/EP/CP 并行扩展至 1T 级 MoE。要求 CUDA 13，推荐容器方式运行；PyPI 上的 molt-rl 包不是受支持的安装路径。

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

- Gymnasium 对齐的 Env.step()/ChatAgent.run() 奖励接口，覆盖 grader、多轮工具、VLM 环境
- Ray + vLLM 全异步运行时，rollout、训练与权重同步重叠执行
- 单一检查点目录同时服务 vLLM 与训练器，无权重转换
- TP/EP/CP 并行与 Adam CPU offload，同一入口点覆盖 4B 至 753B 模型

## 适用场景

- 对 LLM/VLM agent 做多轮工具调用的强化学习训练
- 在单节点调通后扩展到大规模 MoE 模型的 RL 实验
- 以自定义 Python 奖励函数（含 LLM judge）训练策略

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L3: **A Hugging Face-native, minimal, and scalable framework for agentic RL research.**
> L40: multi-turn tool loop, a VLM environment, or an LLM judge. Three components do the rest. **Ray**
> L41: places the processes and runs the async queues, **vLLM** generates the rollouts, and **NeMo

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA-NeMo/labs-molt 星数(近 25 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04"]
    y-axis "stars" 1185 --> 1437
    line [1209, 1210, 1206, 1219, 1265, 1272, 1284, 1286, 1290, 1292, 1333, 1360, 1361, 1379, 1390, 1397, 1401, 1404, 1406, 1407, 1409, 1411, 1412, 1414, 1416]
```

2026-11-01 1,209 → 2026-12-04 1,416（+207）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `633af7f9964e` · [字段定义](../../DATASET.md)*
