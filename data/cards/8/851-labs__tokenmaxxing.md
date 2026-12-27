# 851-labs/tokenmaxxing

⭐ 107 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/851-labs/tokenmaxxing) · [官网](https://tokenmaxxing.sh) · 组织维护

**同步并公示 coding agent token 用量的本地 CLI 与排行榜**

基于 ccusage 构建的本地 CLI：读取本机各 coding agent 的会话日志，汇总为按天的 token 数与 API 等价花费，同步到用户的公开主页，并按 7 天/30 天/全部时间提供排行榜比较。通过 npm 全局安装，`bootstrap` 完成登录、存量同步与后台定时同步配置，支持 macOS launchd、Linux systemd/cron/runit、Windows Task Scheduler。隐私上仅上传日聚合数据（日期、模型名、agent 名、token 数、费用），不上传提示词、代码或会话内容。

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

- 基于 ccusage 读取本机 coding agent 用量并生成日聚合
- 公开主页与 7 天/30 天/全时段排行榜
- 支持 19 种 coding agent 的日志读取与自定义配置目录环境变量
- 后台服务覆盖 launchd/systemd/cron/runit/Task Scheduler，支持 --dry-run 预览上报内容

## 适用场景

- 统计我在多个 coding agent 上的 token 消耗与等价花费
- 和朋友比较近 30 天的 token 用量排行榜
- 在多台设备间聚合同步用量数据

## 场景标签

 · 领域:开发者工具/用量统计

## 证据(README 行号)

> L5:  A local CLI, built on ccusage, that syncs your token usage with everyone else.
> L44: tokenmaxxing uses ccusage to read local coding-agent
> L46: aggregates to your public profile. The leaderboard lets you compare spend or

## 星数曲线

```mermaid
xychart-beta
    title "851-labs/tokenmaxxing 星数(近 10 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-02", "2026-12-09", "2026-12-12", "2026-12-15", "2026-12-21", "2026-12-22", "2026-12-26", "2026-12-27"]
    y-axis "stars" 97 --> 108
    line [98, 99, 100, 101, 102, 104, 105, 106, 107, 107]
```

2026-11-28 98 → 2026-12-27 107（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `c4b8b8dc9001` · [字段定义](../../DATASET.md)*
