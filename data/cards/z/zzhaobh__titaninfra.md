# zzhaobh/titaninfra

⭐ 28 · Python · BSD-3-Clause · 推送 2026-12-07 · [GitHub](https://github.com/zzhaobh/titaninfra) · 个人维护 · 中文 README

**基于 TorchTitan 的 LLM 全栈训练框架：预训练/SFT/CPT/RL 统一 API**

以弹性数据流为核心的 LLM 训练框架，在 TorchTitan 分布式运行时上统一 Pretrain、SFT、CPT 三阶段训练为同一套 API，并提供 GRPO、多轮 PPO 等 RL 模块。提供 MDS 流式数据转换、两层 packing、token 级调度、DP 感知分片、DCP checkpoint 恢复、DCP↔HF 权重转换、MoE 监控与自定义 GPU kernel。支持 Qwen、Llama、DeepSeek、Kimi-VL 等模型家族配置。经 Python 3.12 + PyTorch 2.15 验证，真实训练需 GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同一 API 覆盖 Pretrain/SFT/CPT，无需更换 trainer、分布式运行时或 checkpoint 格式
- 弹性数据流水线：MDS 转换、两层 packing、三种混合模式、确定性恢复
- RL 模块：GRPO、critic-free PPO、有界多轮 rollout、Monarch + vLLM rollout
- DCP ↔ HuggingFace safetensors checkpoint 转换与诊断工具

## 适用场景

- 从零预训练大模型并统一管理 SFT/CPT 流程
- 对已有 HF 权重做继续预训练或指令微调
- 运行单轮 GRPO 或多轮工具调用 RL 训练

## 场景标签

`微调` `模型训练` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L7: **A full-stack LM development framework built around elastic data streams.**
> L14: framework—not a thin wrapper around fine-tuning tools. With TorchTitan as the
> L102: |**RL training**|Native message-centric GRPO and critic-free PPO: typed recipe, function/message environments with

## 星数曲线

```mermaid
xychart-beta
    title "zzhaobh/titaninfra 星数(近 3 点)"
    x-axis ["2026-12-07", "2026-12-10", "2026-12-11"]
    y-axis "stars" 26 --> 29
    line [27, 28, 28]
```

2026-12-07 27 → 2026-12-11 28（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `580980ac3b3d` · [字段定义](../../DATASET.md)*
