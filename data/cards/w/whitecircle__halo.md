# whitecircle/halo

⭐ 2,765 · Python · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/whitecircle/halo) · [官网](https://whitecircle.com/halo) · 组织维护

**训练大语言与多模态模型的开源框架**

White Circle 开发的开源训练框架，覆盖预训练、SFT、偏好优化、蒸馏、奖励、分类与嵌入模型训练及异步多轮强化学习。同一代码库可在单 GPU 或多节点运行，支持 EP/CP/TP/ETT/PP 并行、FSDP2、BF16 训练与分布式 rollout。直接训练 Hugging Face 模型，检查点保持标准 SafeTensors 格式。通过 PyPI 的 whitehalo 启动器拉取 Blackwell 或 Hopper 架构对应的 Docker 镜像运行，宿主机无需安装 torch 或 CUDA。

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

- 单一代码库覆盖预训练、SFT、DPO、蒸馏与异步多轮 RL
- EP/CP/TP/ETT/PP 五种并行策略，配置期拒绝不支持的组合
- 检查点为标准 SafeTensors，可用 from_pretrained 加载
- 异步 RL：训练与 rollout 服务分离进程，经 NCCL 推送权重

## 适用场景

- 对自有 Hugging Face 模型做 SFT 或 LoRA 微调
- 运行带环境交互的异步 GRPO 多轮强化学习
- 在多节点集群上做 MoE 大模型的分布式训练

## 场景标签

`微调` `模型训练` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L14: Halo is an open-source framework from White Circle for training large language and multimodal models. It covers pre
> L16: The same codebase runs on a single GPU or across multiple nodes, with expert, context, tensor, expert-tensor and pi

## 星数曲线

```mermaid
xychart-beta
    title "whitecircle/halo 星数(近 27 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 1099 --> 2916
    line [1250, 1288, 1321, 1631, 2182, 2361, 2409, 2430, 2437, 2479, 2559, 2618, 2692, 2699, 2708, 2733, 2739, 2743, 2749, 2752, 2755, 2760, 2761, 2762, 2764, 2765, 2765]
```

2026-11-28 1,250 → 2026-12-27 2,765（+1,515）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `2447c2d83eb2` · [字段定义](../../DATASET.md)*
