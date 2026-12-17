# 851-labs/tokenmaxxing

⭐ 104 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/851-labs/tokenmaxxing) · [官网](https://tokenmaxxing.sh) · 组织维护

**汇总本地 AI 编码工具 token 用量并公开排行的 CLI**

基于 ccusage 构建的本地命令行工具：读取本机各编码 Agent 的会话记录，折算为每日 token 数与 API 等价花费，同步到用户的公开主页，并提供 7 天/30 天/全时段的花费与 token 排行榜。支持后台定时同步（macOS launchd、Linux systemd/cron/runit、Windows 任务计划），仅上传日级聚合数据，不包含提示词、文件路径或代码内容。通过 npm 全局安装，bootstrap 命令完成登录、首次同步与主页开启。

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

- 基于 ccusage 读取本地 19 种编码 Agent 的用量记录并折算 API 等价花费
- 公开主页与排行榜，支持 7 天/30 天/全时段对比
- 跨平台后台定时同步（launchd/systemd/cron/runit/Task Scheduler），支持无 systemd 的手动模式
- 仅上传日级聚合数据，可用 --dry-run 预览上传内容

## 适用场景

- 统计并展示自己在多个编码 Agent 上的 token 消耗与花费
- 在排行榜上与他人比较近期的用量与花费
- 在多台设备间聚合同步使用数据

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L5:  A local CLI, built on ccusage, that syncs your token usage with everyone else.
> L44: tokenmaxxing uses ccusage to read local coding-agent
> L46: aggregates to your public profile. The leaderboard lets you compare spend or

## 星数曲线

```mermaid
xychart-beta
    title "851-labs/tokenmaxxing 星数(近 10 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-23", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-09", "2026-12-12", "2026-12-15", "2026-12-17"]
    y-axis "stars" 94 --> 105
    line [95, 96, 97, 98, 99, 100, 101, 102, 104, 104]
```

2026-11-18 95 → 2026-12-17 104（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `d8c7955120b0` · [字段定义](../../DATASET.md)*
