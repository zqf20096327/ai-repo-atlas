# bandr-ai/opentrain

⭐ 80 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/bandr-ai/opentrain) · [官网](https://bandr.ai/write-up/opentrain/) · 组织维护

**用 Agent 为开源模型做后训练：自动找数据、训练并发布**

OpenTrain 是一个后训练 Agent：用户给出改进目标，它读取本地文件、数据集与编码 Agent 会话日志，检索 Hugging Face/Kaggle/GitHub 数据，构建评分检查，在 prompt 优化、SFT、拒绝采样、蒸馏与 RL 之间做选择并执行训练，逐版本打分后发布胜出版本，输出为 OpenAI 兼容端点或 GGUF 导出。Agent 可运行在 Claude、ChatGPT、Cursor 订阅或任意 OpenAI 兼容服务器上；训练在本地 Mac（Unsloth MLX）、自有 GPU 或 Modal/RunPod 等云上完成。付费步骤需用户批准，会话日志默认上传 Bandr（可关闭）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Agent 自动完成找数据、建评分、选方法、训练与发布的完整后训练流程
- 支持本地 Mac 训练（Unsloth MLX），也支持 Modal/RunPod/Tinker/Fireworks 等云端
- 训练循环可插拔：Unsloth（默认）、TRL、ART、SkyRL 或自定义命令
- 提供 MCP 安装方式，可从 Claude Code 中调用

## 适用场景

- 用自己的代码仓库和编码会话历史训练专属编码模型
- 在 Mac 上把小模型针对客服工单等任务做微调
- 在不增加按 token 费用的前提下复用已有的 Claude/ChatGPT/Cursor 订阅跑 Agent

## 场景标签

`微调` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L3: ### The agent that post-trains open models
> L5: Tell it what to get better at. It finds the data, picks the method, trains the model and ships it.
> L20: is better. OpenTrain's agent does all of it.

## 星数曲线

```mermaid
xychart-beta
    title "bandr-ai/opentrain 星数(近 8 点)"
    x-axis ["2026-12-14", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 5 --> 86
    line [11, 12, 13, 15, 17, 36, 54, 80]
```

2026-12-14 11 → 2027-01-01 80（+69）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `fbcb81afa0a8` · [字段定义](../../DATASET.md)*
