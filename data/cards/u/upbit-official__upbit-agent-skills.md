# upbit-official/upbit-agent-skills

⭐ 38 · 推送 2026-11-26 · [GitHub](https://github.com/upbit-official/upbit-agent-skills) · 组织维护

**让 AI agent 通过自然语言操作 Upbit 数字资产交易的技能包**

基于 Upbit API 构建的 AI agent 技能集：安装后为当前编码 agent（Claude Code、Cursor、Codex 等）注入 upbit 技能，经配套的 upbit-cli 执行 REST API 操作，涵盖下单、行情查询、余额查询、充值与提现。通过 `npx skills add` 安装，需 Node.js 18+ 与 CLI v1.0.1+，凭据经 CLI 配置或环境变量提供，支持印尼站点环境切换。目标用户为开发者与希望以自然语言交易、减少从零写代码负担的交易者。当前处于初始发布阶段，暂不开放 Issues/PR。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 通过自然语言让 AI agent 执行行情查询、余额查询与下单等 Upbit 功能
- 与 Upbit API 的 CLI（upbit-cli）集成，凭据保存于 ~/.upbit/config 复用
- 支持 -g 全局安装与 --environment id 切换印尼站点
- 提供韩英双语 README

## 适用场景

- 用自然语言让编码 agent 帮我查行情、查余额、下订单
- 搭建自己的 AI 辅助数字资产交易环境
- 为面向 Upbit API 的 agent 开发减少从零编写代码的工作量

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L5: AI agent skills built on the Upbit API, for digital asset trading.
> L7: Upbit Skills enables AI agents to perform key Upbit functions through natural language, such as checking market data
> L19: This installs the skill for your active coding agent (Claude Code, Cursor, Codex, etc.). Use `-g` for global instal

## 星数曲线

```mermaid
xychart-beta
    title "upbit-official/upbit-agent-skills 星数(近 4 点)"
    x-axis ["2026-11-07", "2026-11-29", "2026-11-30", "2026-12-07"]
    y-axis "stars" 36 --> 39
    line [38, 37, 38, 38]
```

2026-11-07 38 → 2026-12-07 38（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `c859d5913573` · [字段定义](../../DATASET.md)*
