# NVIDIA-NeMo/labs-molt

⭐ 1,420 · Python · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/NVIDIA-NeMo/labs-molt) · [官网](https://nvidia-nemo.github.io/labs-molt/) · 组织维护

**面向研究者的 agentic RL 训练框架，基于 HuggingFace 生态**

Molt 是一个面向 agentic 强化学习研究的开源框架，由 Ray 调度进程、vLLM 生成 rollout、NeMo AutoModel + FSDP2 训练单个 actor。奖励以 Python 编写（Env 或 ChatAgent），支持 grader、多轮工具循环、VLM 环境与 LLM-as-judge。模型保持 HuggingFace 布局的普通 PyTorch 模块，同一 checkpoint 目录同时服务 vLLM 与训练器，无需权重转换。RL 路径约 9.2K 行代码，通过 TP/EP/CP 与 Adam CPU offload 支持 1T 级 MoE。要求 CUDA 13，PyPI 包非受支持安装路径。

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

- Gymnasium 对齐的 Env.step()/ChatAgent.run() 奖励接口，任意 Python 可作为奖励
- vLLM 与训练器共用同一 HuggingFace checkpoint 目录，无需权重转换
- FSDP2 + TP/EP/CP 支持 4B 至 1T 级 MoE，同一路径共享入口
- 提供 Docker 镜像与本地 pip 安装两种方式，含 SFT 与 RL 入口

## 适用场景

- 为多轮工具调用 agent 训练做 RL 研究
- 在多节点 GPU 集群上训练大参数量 MoE 模型
- 用自定义 Python 奖励函数（如 LLM judge）做 RLVR 实验
- 同一框架先做 SFT 再接 agentic RL

## 场景标签

`强化学习` `微调` · 领域:训练与推理

## 证据(README 行号)

> L3: **A Hugging Face-native, minimal, and scalable framework for agentic RL research.**
> L40: multi-turn tool loop, a VLM environment, or an LLM judge. Three components do the rest. **Ray**
> L41: places the processes and runs the async queues, **vLLM** generates the rollouts, and **NeMo

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA-NeMo/labs-molt 星数(近 24 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-08"]
    y-axis "stars" 1199 --> 1439
    line [1219, 1265, 1272, 1284, 1286, 1290, 1292, 1333, 1360, 1361, 1379, 1390, 1397, 1401, 1404, 1406, 1407, 1409, 1411, 1412, 1414, 1416, 1419, 1419]
```

2026-11-08 1,219 → 2026-12-08 1,419（+200）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `c4506c7acf8a` · [字段定义](../../DATASET.md)*
