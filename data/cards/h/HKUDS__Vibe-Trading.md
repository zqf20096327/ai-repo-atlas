# HKUDS/Vibe-Trading

⭐ 40,005 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/HKUDS/Vibe-Trading) · [官网](https://vibetrading.wiki/) · 组织维护 · 中文 README

**个人量化交易 Agent：研究、回测与交易能力一站式集成**

基于 Python/FastAPI/React 的个人交易 Agent，通过一条 pip 命令安装。提供回测引擎（覆盖美股、A 股、港台、欧洲、日本、加密、期权、外汇等市场）、影子账户、Research Lab、Options Lab、跨会话记忆（~/.vibe-trading/memory/ 下的文件式记忆与投资论点回顾）、87 个技能目录按需加载工具、MCP 接口与 Web/CLI/API 多端使用方式，支持多 Agent 协作研究（lead agent 分派任务给 specialists），接入约 20 个券商连接器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.9 天,年发版 13,180 位贡献者
- 涨星:近 1 天 **+87**(自 20261016 起算)
- 安装:pypi 包 `vibe-trading-ai` 月下载 6,681
- 平台:— · 协议:MCP

## 能力要点

- 87 个交易研究技能目录，工具定义按需加载以降低上下文消耗
- 跨会话文件式记忆：用户档案、笔记、投资论点及 1/3/6 个月自动回顾
- 多市场回测引擎与本地行情数据网关（25 个数据源）
- 多 Agent 研究预览（lead agent 分派、共享 token 预算、隔离回测）

## 适用场景

- 用自然语言提出策略假设并由 Agent 回测验证
- 跨市场（A股/美股/加密/期权）的量化研究与管理
- 让 Agent 基于记忆跟踪个人投资论点的后续表现

## 场景标签

`金融量化` `多智能体` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Vibe-Trading: Your Personal Trading Agent
> L51: - **2026-12-12** 🔬 **Desk preview for multi-agent research** — Start a study with `/desk run` and keep chatting whi
> L63: - **2026-12-07** 🧹 **Leaner skill catalog and a dependency security refresh** — Four overlapping skills are merged 

## 星数曲线

```mermaid
xychart-beta
    title "HKUDS/Vibe-Trading 星数(近 25 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 38145 --> 40174
    line [38314, 38387, 38442, 38489, 38542, 38612, 38648, 38699, 38740, 38924, 38992, 39077, 39182, 39310, 39397, 39486, 39564, 39620, 39707, 39751, 39796, 39895, 39943, 39962, 40005]
```

2026-11-15 38,314 → 2026-12-14 40,005（+1,691）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 mid · 依据 README sha `474261a33ade` · [字段定义](../../DATASET.md)*
