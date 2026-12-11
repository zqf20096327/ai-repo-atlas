# NVIDIA-NeMo/labs-molt

⭐ 1,420 · Python · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/NVIDIA-NeMo/labs-molt) · [官网](https://nvidia-nemo.github.io/labs-molt/) · 组织维护

**面向科研的 Hugging Face 原生智能体 RL 训练框架**

以智能体强化学习研究为目标的框架：模型保持 Hugging Face/PyTorch 原生格式，Ray 负责进程编排与异步队列，vLLM 生成 rollout，NeMo AutoModel + FSDP2 训练单一 actor，一套 checkpoint 同时服务推理与训练。提供 Gymnasium 风格的 Env/ChatAgent 接口定义奖励，支持多轮工具调用、VLM 环境与 LLM-as-judge。RL 路径约 9.2K 行代码，通过 TP/EP/CP 扩展至 1T 级 MoE，同一入口点覆盖 4B 到 753B 模型。需 CUDA 13 环境，官方推荐容器方式运行，PyPI 包声明为不受支持的安装路径。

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

- Ray + vLLM + NeMo AutoModel/FSDP2 的全异步智能体 RL 运行时
- Env/ChatAgent 的 Gymnasium 风格 API，Python 函数即可作为奖励
- 一个 checkpoint 目录同时服务 vLLM 与训练器，无需权重转换
- TP/EP/CP 并行与 Adam CPU offload，扩展至 1T 级 MoE

## 适用场景

- 为多轮工具调用或 VLM 任务训练智能体策略
- 对 4B 到百亿级参数 MoE 模型做 RLVR/RLHF 实验
- 在单节点或 Slurm 集群上复现论文中的 RL 训练配方

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L3: **A Hugging Face-native, minimal, and scalable framework for agentic RL research.**
> L40: multi-turn tool loop, a VLM environment, or an LLM judge. Three components do the rest. **Ray**
> L44: to write and no weights to convert. The whole RL path is **~9.2K lines, and it scales to 1T-class

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA-NeMo/labs-molt 星数(近 22 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-11"]
    y-axis "stars" 1271 --> 1433
    line [1284, 1286, 1290, 1292, 1333, 1360, 1361, 1379, 1390, 1397, 1401, 1404, 1406, 1407, 1409, 1411, 1412, 1414, 1416, 1419, 1420, 1420]
```

2026-11-12 1,284 → 2026-12-11 1,420（+136）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `eac5ce140dd9` · [字段定义](../../DATASET.md)*
