# jordan-gibbs/prosode

⭐ 93 · JavaScript · MIT · 推送 2026-12-12 · [GitHub](https://github.com/jordan-gibbs/prosode) · [官网](https://prosode.dev) · 个人维护

**为编程 agent 训练个人文风 LoRA 的工具：按你的语料微调改写文案**

Prosode 在 pre-RLHF 的 Qwen/Qwen3.5-9B-Base 权重上，用 20-200 条真实写作样本训练私人文风 LoRA 适配器，并搭配 NLI 语义事实重排（cross-encoder/nli-deberta-v3-small）。工作流是编程 agent 提供事实要点，微调模型负责用用户本人的文风渲染成文。流程包括样本清洗（去签名/引文/AI 粘贴）、事实抽取、LoRA 训练（r=32）与 MCP 暴露。支持托管 MCP（OAuth 2.1）或自托管，自托管需 Python 3.10+ 与 24GB+ VRAM 的 CUDA GPU。托管服务首例免费，其后收费。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在 pre-RLHF Qwen3.5-9B-Base 上训练私人文风 LoRA（r=32, alpha=64）
- 推理时 K=6 候选经 NLI 重排与精确锚点检查，保留事实数字与 URL
- 通过 Streamable HTTP MCP 或本地 stdio MCP 接入编程 agent
- 含 Zero-Orphan Cleanroom 样本清洗与 SKILL.md/AGENTS.md 等 agent 驱动安装文件

## 适用场景

- 让 Claude Code/Cursor 等 agent 输出的文案改写成我的个人文风
- 用自己的聊天/邮件样本训练专属 LoRA 语音
- 在 24GB+ CUDA GPU 上自托管完整训练与推理管线

## 场景标签

`AI 写作` `微调` · 领域:内容生成

## 证据(README 行号)

> L15: Prosode trains private voice LoRA adapters on pure pre-RLHF `Qwen/Qwen3.5-9B-Base` weights from 20 to 200 real writ
> L32: For **T3 Code** (Settings / MCP Gateway), **Claude** (Settings -> Connectors -> Add custom connector), **Cursor**, 

## 星数曲线

```mermaid
xychart-beta
    title "jordan-gibbs/prosode 星数(近 5 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 69 --> 95
    line [71, 75, 74, 88, 93]
```

2026-12-13 71 → 2026-12-17 93（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `c137a3b5dec1` · [字段定义](../../DATASET.md)*
