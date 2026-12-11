# modelscope/ms-swift

⭐ 16,282 · Python · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/modelscope/ms-swift) · [官网](https://swift.readthedocs.io/zh-cn/latest/) · 组织维护 · 中文 README

**ModelScope 出品的 LLM/多模态模型微调训练框架**

ms-swift 是 ModelScope 社区的纯文本与多模态模型训练框架，覆盖 600+ 文本模型与 400+ 多模态模型。核心机制：提供 CLI（pt/sft/rl/infer/deploy/eval/export/merge）与 Python API（swift.dev 配置类）两条路径，支持 transformers 与 Megatron 双后端及 TP/PP/CP/EP/VPP 并行；内置 GRPO/PPO/GKD/DPO 等 RLHF 与偏好学习方法，支持 LoRA 与全参数训练、量化导出（GPTQ/AWQ/FP8/BNB）和 OpenAI 兼容端点部署；v5 引入远程训练（twinkle-server）与 TrainBench WebUI。使用需自行安装 PyTorch，双 CLI 通过环境变量切换 v4/v5。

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

- 支持 transformers 与 Megatron 双后端，CLI 配置分布式并行（TP/PP/CP/EP/VPP）
- GRPO/DAPO/GSPO/PPO/GKD/DPO 等 RLHF 与偏好训练算法，含 Agentic RL 沙箱
- 覆盖 NVIDIA/AMD GPU、Ascend NPU、昆仑芯、摩尔线程等 8 类硬件平台
- 内置 150+ 数据集，支持量化导出与 OpenAI 兼容端点部署

## 适用场景

- 对开源 LLM 或多模态模型做 LoRA 或全参数微调
- 用 GRPO/PPO 等方法做在线强化学习与蒸馏训练
- 在昇腾/昆仑芯等国产硬件上训练大模型
- 训练后量化导出并部署推理端点

## 场景标签

`微调` `强化学习` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L19: **ms-swift** is ModelScope's training framework for text-only and multimodal models. It supports **600+ text-only m
> L22: - **Configure distributed training from the CLI.** Select the transformers or Megatron backend with `--backend` and

## 星数曲线

```mermaid
xychart-beta
    title "modelscope/ms-swift 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 16077 --> 16300
    line [16095, 16101, 16104, 16105, 16115, 16118, 16125, 16131, 16136, 16138, 16142, 16151, 16172, 16181, 16187, 16191, 16190, 16199, 16213, 16221, 16236, 16242, 16248, 16263, 16282, 16282]
```

2026-11-12 16,095 → 2026-12-11 16,282（+187）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `7db7e5a1f9b7` · [字段定义](../../DATASET.md)*
