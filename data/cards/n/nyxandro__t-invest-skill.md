# nyxandro/t-invest-skill

⭐ 50 · TypeScript · MIT · 推送 2026-11-05 · [GitHub](https://github.com/nyxandro/t-invest-skill) · 个人维护

**让 AI 代理经 T-Invest API 查询与操作券商账户的技能**

面向 Claude Code、Codex、OpenCode、Cursor 等支持 Agent Skills 的代理的分发格式技能（.skill 包）。用户以自然语言提问，代理调用内置 CLI 经 T-Invest API 读取真实账户数据并执行交易，覆盖持仓与 XIRR 收益、行情与技术指标、债券/股票筛选、资讯以及限价单与止损单。默认 readonly 模式，实盘交易需环境变量开关与逐笔确认，含流动性检查、幂等键与交易日志。需 Node.js 20+，单文件 CLI，token 配置于 ~/.config/tinvest/.env。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 sandbox/readonly/full 三种令牌模式，默认 readonly
- 实盘每笔交易需确认并含流动性检查、幂等键与交易日志
- CLI 本地计算 XIRR、债券 YTM 与久期
- 支持 Claude Code 插件、npx skills、install.sh 与 .skill 包四种安装方式

## 适用场景

- 用自然语言查询持仓、收益与分红日历
- 按 YTM 与期限筛选债券
- 经代理提交买卖订单并逐笔确认

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L15: Скилл для Claude Code, Codex, OpenCode, Cursor и других агентов, которые понимают Agent Skills и
> L17: отвечает по реальным данным счёта через T-Invest API, а
> L46: |Claude Code, Codex, OpenCode, Cursor и другие|`npx skills add nyxandro/t-invest-skill`|

## 星数曲线

```mermaid
xychart-beta
    title "nyxandro/t-invest-skill 星数(近 9 点)"
    x-axis ["2026-10-29", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-15", "2026-11-26", "2026-12-01"]
    y-axis "stars" 45 --> 51
    line [46, 47, 48, 46, 47, 48, 49, 50, 50]
```

2026-10-29 46 → 2026-12-01 50（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `8036c3f9e722` · [字段定义](../../DATASET.md)*
