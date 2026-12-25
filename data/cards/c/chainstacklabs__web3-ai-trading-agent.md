# chainstacklabs/web3-ai-trading-agent

⭐ 72 · Python · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/chainstacklabs/web3-ai-trading-agent) · [官网](https://chainstack.com) · 组织维护

**在 BASE 链上构建自主 Web3 AI 交易代理的实战教程**

Chainstacklabs 发布的教程型项目：在 BASE 区块链上通过 Uniswap V4 构建 ETH-USDC 交易代理，从手动交易逐步演进到完全自主的 LLM 代理。本地优先架构：MLX-LM 做 LoRA 微调，Ollama 提供本地推理，PyTorch 构建生成对抗网络做合成数据，Gymnasium 提供强化学习环境，Foundry 分叉主网实现纸面交易测试。README 声明仅供学习、不可用于生产，模型管线采用 teacher-student 蒸馏（QwQ 32B 经 OpenRouter 蒸馏到 Qwen 2.5 3B）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MLX-LM LoRA 微调 + Ollama 本地推理的本地优先管线
- teacher-student 蒸馏：QwQ 32B → Qwen 2.5 3B
- GAN 合成数据与 Gymnasium 强化学习训练交易策略
- Foundry 分叉 BASE 主网实现纸面交易测试

## 适用场景

- 学习 Web3 AI 交易代理的完整开发流程
- 在本地微调金融领域交易模型
- 用 Foundry 分叉主网做不花真钱的策略回测
- 在本地运行 LLM 驱动的链上交易决策

## 场景标签

`金融量化` `教程课程` `微调` `强化学习` · 领域:学习与行业

## 证据(README 行号)

> L17: This project builds a Web3 AI trading agent that operates on the ETH-USDC pair on BASE blockchain using Uniswap V4.
> L22: - **Local-first approach**: As much as possible runs on your machine
> L118: ### Installation and setup

## 星数曲线

```mermaid
xychart-beta
    title "chainstacklabs/web3-ai-trading-agent 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-30", "2026-12-25"]
    y-axis "stars" 69 --> 73
    line [70, 71, 72, 72]
```

2026-11-26 70 → 2026-12-25 72（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `0a87937f171b` · [字段定义](../../DATASET.md)*
