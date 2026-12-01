# whitecircle/halo

⭐ 1,321 · Python · NOASSERTION · 推送 2026-11-29 · [GitHub](https://github.com/whitecircle/halo) · [官网](https://whitecircle.com/halo) · 组织维护

**面向开发者的大语言/多模态模型分布式训练框架**

White Circle 开源的模型训练框架，覆盖预训练、SFT、偏好优化与全异步多轮强化学习。核心机制是直接在 Hugging Face 模型上叠加并行能力（EP/CP/TP/ETP/PP、FSDP2），检查点保持标准 SafeTensors 格式；训练与 rollout 以独立进程异步运行，多轮环境 rollout 以 Ray actor 对接 vLLM/SGLang 服务器。分发方式为按 GPU 架构区分的 Docker 镜像，配套 whitehalo PyPI 启动器与 halo CLI；README 同时给出与 Megatron Bridge、TRL、NeMo 的基准数据表。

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

- 支持预训练、SFT、偏好优化、蒸馏与全异步多轮 RL，共享同一套并行与检查点基础设施
- EP/CP/TP/ETP/PP 五种并行轴可独立配置并可组合，FSDP2/DTensor/DeepEP 构建
- 直接训练 Hugging Face 模型，检查点保持标准 SafeTensors 可用 from_pretrained 加载
- 镜像内置面向 Claude Code/Codex 的 agent skills 与独立的 agent-docs 技术参考

## 适用场景

- 在单 GPU 或多节点上训练/微调大语言与多模态模型
- 运行带环境交互的多轮异步 GRPO 强化学习
- 对 MoE 模型做 LoRA 训练并同步 adapter 到 vLLM 推理服务器
- 合并 EP 分片检查点、量化导出等训练后处理

## 场景标签

`模型训练` `微调` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L15: Halo is an open-source framework built by White Circle for training large language and multimodal models. It suppor
> L17: The same codebase runs on one GPU or across multiple nodes, with expert, context, tensor, expert-tensor and pipelin
> L51: - RL is asynchronous, with training and rollout serving in separate processes. Multi-turn environment rollouts run 

## 星数曲线

```mermaid
xychart-beta
    title "whitecircle/halo 星数(近 22 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 786 --> 1369
    line [834, 835, 838, 839, 834, 851, 855, 857, 860, 861, 862, 863, 864, 867, 868, 869, 1151, 1198, 1250, 1288, 1321, 1321]
```

2026-10-29 834 → 2026-12-01 1,321（+487）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `d8414a431a85` · [字段定义](../../DATASET.md)*
