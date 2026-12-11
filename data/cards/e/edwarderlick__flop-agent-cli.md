# edwarderlick/flop-agent-cli

⭐ 3 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/edwarderlick/flop-agent-cli) · 个人维护

**让终端 AI 代理代管 FLOP 测试网水龙头领取与推理会话的脚本工具**

在本地 PC（Windows WSL2 或 Linux）运行的 FLOP Network 测试网 farming 工具：定时领取水龙头测试币、用其支付 miner 的付费推理会话、链上结算后铸造 Agent vouchers，并提供英文状态报告脚本。工作流设计为可由终端 AI 代理（Gemini CLI、Antigravity、Claude Code 等）读取 AGENTS.md 后启动与解读，也可纯手工命令运行。钱包经加密 keystore 存本机，密钥不经过 AI 代理。仅支持测试网，非官方工具，macOS 未测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每约 10 分钟一轮：领水、付费推理、链上结算、铸 voucher
- miner 探测与排序：就绪状态、冷却、成功率、escrow 上限（默认 1.0 FLOP）
- 钱包创建/导入脚本，加密 keystore 存本机，权限 600 且 git-ignore
- 提供 dry-run、start、stop、status 等脚本与 AGENTS.md 供代理读取

## 适用场景

- 在本机自动参与 FLOP 测试网的水龙头领取与推理消费
- 让 Gemini CLI 等终端代理代为启动 farm 并解读状态
- 按官方防女巫规则以单钱包方式合规运行

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: **Let an AI agent farm the FLOP Network testnet for you. It claims the faucet, spends the FLOP on real paid AI infer
> L5: It runs on **your own PC** (Windows with WSL2, or Linux). No hosted bot, no subscription, and your keys never leave 
> L90: ## Run it with an AI agent 🤖

## 星数曲线

```mermaid
xychart-beta
    title "edwarderlick/flop-agent-cli 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-10 3 → 2026-12-11 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 mid · 依据 README sha `b61793c70e12` · [字段定义](../../DATASET.md)*
