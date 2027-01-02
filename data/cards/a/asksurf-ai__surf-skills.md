# asksurf-ai/surf-skills

⭐ 77 · 推送 2026-12-18 · [GitHub](https://github.com/asksurf-ai/surf-skills) · [官网](https://skills.sh/asksurf-ai/surf-skills/surf) · 组织维护

**给 AI agent 接入加密货币数据的技能包（83+ 端点）**

基于 Surf 数据平台的 agent 技能包：通过 SKILL.md 指令文件教会 AI agent 使用 surf CLI，把自然语言请求映射到 83+ 个 API 端点，覆盖价格、交易所、钱包、代币、预测市场（Polymarket/Kalshi）、链上 SQL 等 10 个数据域，支持 40+ 区块链。依赖 Surf CLI 运行，无 API key 时每日 30 次免费额度，完整访问需注册授权。通过 npx skills add 安装，兼容支持 skills 协议的 agent。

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

- SKILL.md 指令文件驱动 agent 调用 surf CLI，无需代码生成
- 83+ 端点覆盖行情、钱包、预测市场、链上 SQL 等 10 个数据域
- 新端点自动同步 OpenAPI spec，技能包本身无需更新
- 无 API key 每日 30 次免费额度

## 适用场景

- 让编码 agent 直接查询 ETH 价格、BTC 资金费率等行情数据
- 通过自然语言追踪钱包持仓、转账与 DeFi 仓位
- 查询 Polymarket/Kalshi 预测市场赔率与成交量
- 用链上 SQL 任务查询历史交易与 Gas 数据

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L1: # surf-skills — Agent Skills for the Surf Data Platform
> L13: Works with any agent that supports the skills protocol — Claude Code, Codex, and more.
> L84: The skill (`skills/surf/SKILL.md`) is an instruction file that teaches your AI agent to:

## 星数曲线

```mermaid
xychart-beta
    title "asksurf-ai/surf-skills 星数(近 7 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-10", "2026-12-21", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 75 --> 80
    line [77, 79, 78, 77, 76, 77, 77]
```

2026-12-03 77 → 2027-01-02 77（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `6102778ddfe0` · [字段定义](../../DATASET.md)*
