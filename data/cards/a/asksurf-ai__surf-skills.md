# asksurf-ai/surf-skills

⭐ 77 · 推送 2026-11-22 · [GitHub](https://github.com/asksurf-ai/surf-skills) · [官网](https://skills.sh/asksurf-ai/surf-skills/surf) · 组织维护

**让 AI agent 查询加密数据的技能包：83+ 接口**

面向 AI coding agent 的技能包（SKILL.md 指令文件），通过 Surf CLI 接入 Surf 数据平台，覆盖 40+ 区块链、200+ 数据源的加密数据：价格、交易所行情、钱包余额与持仓、代币信息、预测市场（Polymarket/Kalshi）、链上查询等。安装后 agent 按自然语言请求自动发现端点、组织参数、经 CLI 返回结构化 JSON。入门无需 API key，每日 30 次免费额度，完整访问需注册获取 key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个技能覆盖 83+ 端点、40+ 区块链、200+ 数据源
- 自然语言直接查数，agent 自动发现端点与参数
- 无需 API key 即可开始（每日 30 免费额度）
- 上游新增端点自动进入 spec 缓存，无需改仓库

## 适用场景

- 问 ETH 价格或 BTC 资金费率等行情数据
- 查看某代币前 10 持仓钱包与链上转账
- 查询 Polymarket/Kalshi 预测市场赔率与成交
- 用 SQL 查询链上数据目录中的表

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L3: Give your AI coding agent direct access to crypto market data, wallet intelligence, prediction markets, and on-chain
> L76: The skill (`skills/surf/SKILL.md`) is an instruction file that teaches your AI agent to:
> L84: No code generation needed — the agent calls the CLI directly and returns the data.

## 星数曲线

```mermaid
xychart-beta
    title "asksurf-ai/surf-skills 星数(近 8 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-16", "2026-11-29"]
    y-axis "stars" 72 --> 79
    line [75, 76, 77, 73, 77, 78, 77, 77]
```

2026-10-27 75 → 2026-11-29 77（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `9c5a87f05676` · [字段定义](../../DATASET.md)*
