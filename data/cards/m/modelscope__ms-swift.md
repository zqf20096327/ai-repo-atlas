# modelscope/ms-swift

⭐ 16,368 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/modelscope/ms-swift) · [官网](https://modelscope.github.io/ms-swift-space/en/) · 组织维护 · 中文 README

**ModelScope 的 LLM 训练框架：微调与后训练千余种模型**

ms-swift 是 ModelScope 社区面向文本与多模态模型的训练框架，覆盖 600+ 文本模型与 400+ 多模态模型。提供 CLI 与 Python API（swift.dev）两条路径，支持 transformers 与 Megatron 双后端及 TP/PP/CP/EP/VPP 并行配置；训练算法涵盖 SFT、LoRA、DPO/KTO 等偏好学习、GRPO/PPO/GKD 等在线 RL 与蒸馏，以及带沙箱的 Agentic RL。内置 150+ 数据集格式，可经 vLLM/SGLang 推理、导出量化模型并推送至 ModelScope/Hugging Face。v5 引入本地/Ray/remote 三种执行模式与 TrainBench WebUI，并提供 v4 兼容 CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 1.9 天,年发版 42,235 位贡献者
- 涨星:近 1 天 **+9**(自 20261016 起算)
- 安装:pypi 包 `ms-swift` 月下载 49,651

## 能力要点

- 600+ 文本模型与 400+ 多模态模型支持，含 Qwen、DeepSeek、GLM、Kimi 系列
- transformers 与 Megatron 双后端，CLI 配置分布式并行训练
- SFT/LoRA/RLHF/GRPO/Agentic RL 等训练算法，150+ 内置数据集
- TrainBench WebUI 管理训练任务并支持 AutoResearch

## 适用场景

- 用 LoRA 或全参数微调自有模型并部署 OpenAI 兼容接口
- 在单卡或多节点集群上跑 GRPO/PPO 强化学习训练
- 训练多模态模型的 embedding 或 reranker 任务
- 无本地 GPU 时通过 remote 模式连接远程服务训练

## 场景标签

`微调` `强化学习` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L19: **ms-swift** is ModelScope's training framework for text-only and multimodal models. It supports **600+ text-only m
> L22: - **Configure distributed training from the CLI.** Select the transformers or Megatron backend with `--backend` and

## 星数曲线

```mermaid
xychart-beta
    title "modelscope/ms-swift 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 16163 --> 16386
    line [16181, 16187, 16191, 16190, 16199, 16213, 16221, 16236, 16242, 16248, 16263, 16282, 16293, 16299, 16306, 16309, 16323, 16324, 16333, 16339, 16341, 16343, 16348, 16354, 16360, 16366, 16368]
```

2026-11-27 16,181 → 2026-12-26 16,368（+187）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `7d572a52be7f` · [字段定义](../../DATASET.md)*
