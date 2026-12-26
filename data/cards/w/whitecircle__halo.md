# whitecircle/halo

⭐ 2,765 · Python · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/whitecircle/halo) · [官网](https://whitecircle.com/halo) · 组织维护

**训练大语言与多模态模型的开源框架：单卡到多节点统一代码库**

White Circle 开发的开源训练框架，覆盖预训练、SFT、偏好优化、蒸馏、奖励/分类/嵌入模型与异步多轮强化学习。直接训练 Hugging Face 模型且 checkpoint 保持标准 SafeTensors 格式；在既有模型代码上原位添加 EP/CP/TP/ETP/PP 并行与 FSDP2，而非维护分布式副本。训练与 rollout 服务分离进程运行，多轮环境 rollout 以 Ray actor 对接 vLLM/SGLang 服务器。通过 PyPI 的 whitehalo 启动器拉取按 GPU 架构区分的 Docker 镜像运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖预训练、SFT、偏好优化、蒸馏到异步多轮 RL 的训练方法
- EP/CP/TP/ETP/PP 五种并行与 FSDP2，配置时校验组合合法性
- 异步 RL：训练与 rollout 服务分进程，权重经 NCCL 推送至 vLLM/SGLang
- 内置面向编码代理的 agent skills 与 agent-docs 技术参考文档

## 适用场景

- 在单卡或多节点上对 Hugging Face 模型做 SFT/LoRA 微调
- 用异步 GRPO 跑多轮环境强化学习训练
- 训练 MoE 模型并需要专家并行与 all-to-all 通信支持
- 通过配置文件切换预训练/微调/RL 方法而复用同一套分布式实现

## 场景标签

`微调` `模型训练` `强化学习` `多模态` · 领域:感知与多模态

## 证据(README 行号)

> L14: Halo is an open-source framework from White Circle for training large language and multimodal models. It covers pre
> L16: The same codebase runs on a single GPU or across multiple nodes, with expert, context, tensor, expert-tensor and pi
> L41: - RL is asynchronous: training and rollout serving run in separate processes. Multi-turn environment rollouts run a

## 星数曲线

```mermaid
xychart-beta
    title "whitecircle/halo 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 1042 --> 2921
    line [1198, 1250, 1288, 1321, 1631, 2182, 2361, 2409, 2430, 2437, 2479, 2559, 2618, 2692, 2699, 2708, 2733, 2739, 2743, 2749, 2752, 2755, 2760, 2761, 2762, 2764, 2765]
```

2026-11-27 1,198 → 2026-12-26 2,765（+1,567）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `cff9591829fc` · [字段定义](../../DATASET.md)*
