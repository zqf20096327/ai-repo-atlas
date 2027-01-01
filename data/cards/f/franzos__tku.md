# franzos/tku

⭐ 14 · Rust · GPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/franzos/tku) · 个人维护

**为 AI 编码 agent 统计 token 用量、成本与切换账号的 CLI**

本地优先的 CLI 工具：扫描 Claude Code、Codex 等 AI 编码 agent 的本地会话文件，抓取实时定价，按日/月/会话/模型聚合 token 用量与美元成本；提供实时花费监控 watch、模型消耗率 model-burn、终端柱状图 plot、Claude Max/Pro 订阅用量概览（经 Anthropic OAuth API 取利用率）与套餐升降级建议；支持多 Claude 账号暂存与切换（含 Keychain 读写）。订阅功能仅支持 Claude Code 登录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按日/月/会话/模型聚合 token 用量与实时定价成本
- watch 实时花费监控与 model-burn 活跃/日历两种消耗率
- Claude 多账号暂存切换（Linux 凭证文件与 macOS Keychain）
- 订阅用量概览与基于历史周期的套餐升降级建议

## 适用场景

- 统计我在 Claude Code/Codex 上的 token 花费与订阅额度用量
- 多 Claude 账号（个人+工作）之间切换登录
- 实时监控当天 agent 花费并按模型查看消耗速率
- 判断该留在原套餐还是升降级 Max 订阅

## 场景标签

 · 领域:开发者工具/LLM 用量与成本管理

## 证据(README 行号)

> L3: A local-first CLI for Claude Code, Codex and other AI coding agents: token usage, real dollar cost (live pricing), s
> L142: `tku sub` shows a 4-week overview of your Claude Max/Pro subscription usage. It fetches live utilization % from th
> L192: If you use Claude Code with more than one account (personal + work, say), `tku account` keeps a labeled copy of ea

## 星数曲线

```mermaid
xychart-beta
    title "franzos/tku 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-18", "2027-01-01"]
    y-axis "stars" 11 --> 15
    line [12, 14, 14]
```

2026-12-03 12 → 2027-01-01 14（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `927561719dd5` · [字段定义](../../DATASET.md)*
