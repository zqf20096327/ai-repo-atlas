# 851-labs/tokenmaxxing

⭐ 100 · TypeScript · MIT · 推送 2026-12-01 · [GitHub](https://github.com/851-labs/tokenmaxxing) · [官网](https://tokenmaxxing.sh) · 组织维护

**同步各编码 agent token 用量并公开排行的本地 CLI**

基于 ccusage 构建的本地 CLI：读取本机各编码 agent 的使用记录，折算为每日 token 数与 API 等价花费，同步到用户的公开主页；排行榜支持按 7 天、30 天或全部时间比较花费或 token 量。同步幂等，多设备聚合到同一主页。隐私层面仅上传每日聚合数据（日期、模型、agent、token 数、费用），不传输提示词、文件路径或代码。通过 npm 全局安装，后台服务支持 macOS/Linux/Windows。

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

- 读取 Claude Code、OpenAI Codex 等 19 种编码 agent 的本地用量
- 每日聚合同步至公开主页与排行榜（7 天/30 天/全部）
- 仅上传聚合数据，支持 --dry-run 预览载荷
- 通过 ccusage 环境变量发现非默认路径的 agent 记录

## 适用场景

- 统计自己各台机器上编码 agent 的 token 消耗与花费
- 在排行榜上按周期比较用量
- 以聚合方式公开分享用量而不泄露代码内容

## 场景标签

 · 领域:开发者工具/用量监控

## 证据(README 行号)

> L41: tokenmaxxing uses ccusage to read local coding-agent
> L43: aggregates to your public profile. The leaderboard lets you compare spend or

## 星数曲线

```mermaid
xychart-beta
    title "851-labs/tokenmaxxing 星数(近 14 点)"
    x-axis ["2026-10-31", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-19", "2026-11-23", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-03"]
    y-axis "stars" 82 --> 101
    line [84, 83, 88, 89, 90, 91, 94, 95, 96, 97, 98, 99, 100, 100]
```

2026-10-31 84 → 2026-12-03 100（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `c15a4b69863a` · [字段定义](../../DATASET.md)*
