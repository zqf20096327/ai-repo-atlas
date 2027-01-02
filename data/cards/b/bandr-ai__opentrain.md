# bandr-ai/opentrain

⭐ 87 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/bandr-ai/opentrain) · [官网](https://bandr.ai/write-up/opentrain/) · 组织维护

**让 agent 一句话完成开源模型后训练的工具：自选数据与方法并交付权重**

OpenTrain 是一个由 agent 驱动的模型后训练工具：读取论文与代码、构建或检索训练数据、生成评测 grader、在 SFT/拒绝采样/蒸馏/RL 等方法中选择并执行训练，最终以 OpenAI 兼容端点交付胜出版本。agent 可由已有的 Claude/ChatGPT/Cursor 订阅或任意 OpenAI 兼容服务运行；训练在本机（Mac MLX 或自有 GPU）或 Modal/RunPod 等云账户上进行。付费步骤需用户批准，每个决策附来源引用。以 uvx 安装的 CLI/Web 应用形式提供。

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

- 研究/数据/测试/训练/交付全流程由 agent 执行，方法涵盖 SFT、拒绝采样、蒸馏、RL
- 训练循环支持 Unsloth（默认）、TRL、ART、SkyRL 或自定义命令
- Mac 上经 Unsloth MLX 训练，NVIDIA/AMD/Intel GPU 均可训练
- 训练产物以 OpenAI 兼容端点运行，可导出 GGUF 供 Ollama 或 LM Studio 使用

## 适用场景

- 用自己的代码仓库和 coding agent 会话训练专属编程模型
- 在 Mac 上本地微调小模型处理客服工单分类
- 通过 MCP 在 Claude Code 中调用训练流程

## 场景标签

`微调` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L5: Give it a goal. OpenTrain reads the research, finds or makes the data, builds the test, picks the model and the meth
> L35: |**Training**|A better prompt, SFT, rejection sampling, distillation or RL, on Unsloth, TRL, ART, SkyRL or your own

## 星数曲线

```mermaid
xychart-beta
    title "bandr-ai/opentrain 星数(近 9 点)"
    x-axis ["2026-12-14", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 5 --> 86
    line [11, 12, 13, 15, 17, 36, 54, 80, 80]
```

2026-12-14 11 → 2027-01-02 80（+69）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `727f4334ba2f` · [字段定义](../../DATASET.md)*
