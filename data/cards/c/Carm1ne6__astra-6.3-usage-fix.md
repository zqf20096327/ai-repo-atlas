# Carm1ne6/astra-6.3-usage-fix

⭐ 11 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/Carm1ne6/astra-6.3-usage-fix) · 个人维护

**给 Codex 用户的用量报告与 10 个省额度技能包**

面向 Codex CLI/桌面应用的配置套件：安装 10 个 Agent Skills、一段标记式 AGENTS.md 规则块和 `codex -p lean` 精简配置。usage-report 脚本读取本机 Codex 日志，按 5 小时/周窗口统计各会话、模型、effort 的用量与费用；usage-audit 度量 AGENTS.md、MCP 服务器等固定负载。规则引用 OpenAI 文档与工程师帖子（SOURCES.md 标注），不含网络请求。需 Python 3.8+，提供卸载脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- $usage-report 读取本机 Codex 日志，输出 5 小时/周窗口用量与费用明细，支持 --json
- 10 个技能覆盖模型选择、任务简报、缓存命中、上下文控制、子代理与 API 账单
- lean 配置将子代理与 /review 路由到 GPT-6.2 Sol，不改原 config.toml
- 每条规则在 SOURCES.md 标注来源，安装可回滚、可重复执行无副作用

## 适用场景

- 查清 Codex 5 小时限额被哪些会话消耗
- 精简每次请求携带的 AGENTS.md 与 MCP 负载
- 用更便宜的模型跑子代理和代码审查以延长额度

## 场景标签

 · 领域:开发者工具/LLM 用量管理

## 证据(README 行号)

> L25: GPT-6.3 Astra is the best model in Codex, and the fastest way to hit your 5-hour limit. This repo makes the limit l
> L104: **Requirements:** Codex CLI or the desktop app. `codex -p lean` needs Codex 0.134.0 or newer, which reads the sepa

## 星数曲线

```mermaid
xychart-beta
    title "Carm1ne6/astra-6.3-usage-fix 星数(近 6 点)"
    x-axis ["2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-28", "2027-01-02"]
    y-axis "stars" 3 --> 12
    line [4, 5, 8, 9, 11, 11]
```

2026-12-20 4 → 2027-01-02 11（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `6ffb0851c9b4` · [字段定义](../../DATASET.md)*
