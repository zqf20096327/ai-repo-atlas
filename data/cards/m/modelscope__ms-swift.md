# modelscope/ms-swift

⭐ 16,323 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/modelscope/ms-swift) · [官网](https://swift.readthedocs.io/zh-cn/latest/) · 组织维护 · 中文 README

**面向开发者的文本与多模态模型训练/微调/部署框架**

ModelScope 官方的训练框架，覆盖预训练（CPT）、微调（SFT）、偏好对齐（DPO/ORPO 等）与在线强化学习（GRPO/PPO/GKD 等），支持 600+ 纯文本与 400+ 多模态模型。提供 transformers 与 Megatron 双后端、TP/PP/EP 等并行配置、CLI 与 Python API（swift.dev）、Ray 分布式、远程训练模式与量化导出（GPTQ/AWQ/FP8）。双 CLI 设计：v4 为稳定线，v5 为开发线，通过环境变量切换。提供 npm 安装的 TrainBench WebUI 管理训练任务。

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

- 600+ 文本模型与 400+ 多模态模型的 CPT/SFT/DPO/GRPO 训练
- transformers 与 Megatron 双后端，支持 TP/PP/CP/EP/VPP 并行
- GRPO 变体（DAPO/GSPO/CISPO）、PPO、GKD 与 Agentic RL（沙箱/工具调用）
- 多硬件平台支持：NVIDIA/AMD GPU、Ascend NPU、Kunlunxin XPU、Apple MPS、CPU

## 适用场景

- 对 Qwen、DeepSeek 等开源模型做 LoRA 或全参数微调
- 跑 GRPO/PPO 等在线强化学习与蒸馏训练
- 无本地 GPU 时通过远程模式连接 twinkle-server 训练
- 训练后部署 OpenAI 兼容接口并导出量化模型

## 场景标签

`微调` `模型训练` `强化学习` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L19: **ms-swift** is ModelScope's training framework for text-only and multimodal models. It supports **600+ text-only m
> L22: - **Configure distributed training from the CLI.** Select the transformers or Megatron backend with `--backend` and
> L93: |CLI|`swift pt / sft / rl / infer / deploy / eval / export / merge`|Training, inference and deployment with a fixed

## 星数曲线

```mermaid
xychart-beta
    title "modelscope/ms-swift 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 16095 --> 16343
    line [16115, 16118, 16125, 16131, 16136, 16138, 16142, 16151, 16172, 16181, 16187, 16191, 16190, 16199, 16213, 16221, 16236, 16242, 16248, 16263, 16282, 16293, 16299, 16306, 16309, 16323]
```

2026-11-17 16,115 → 2026-12-16 16,323（+208）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `cc448721c674` · [字段定义](../../DATASET.md)*
