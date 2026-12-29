# NotAFlightRisk/token-usage-dashboard

⭐ 17 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/NotAFlightRisk/token-usage-dashboard) · [官网](https://www.npmjs.com/package/token-usage-dashboard) · 个人维护

**本地读取 AI 编程工具会话记录，展示 token 用量与成本**

读取本地 Claude Code、Codex、OpenCode 的会话转录文件，解析历史 token 用量并生成本地仪表盘：年度日历热力图、按工具/模型分组的每日总量、输入/输出/缓存的拆分、项目与提供商归属、订阅 5 小时与 7 天窗口等。统计缓存于本地 SQLite，成本按公开 API 费率估算，可在设置中覆盖价格。全部处理在本机完成；通过 npx、Docker、systemd 服务或源码运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取 Claude Code / Codex / OpenCode 三种本地转录并聚合历史用量
- 用量缓存进本地 SQLite，转录被清理后历史仍保留
- 年度日历热力图与按工具/模型/项目维度的用量拆分
- 支持 npx、Docker、systemd 服务与源码四种运行方式

## 适用场景

- 查看自己在 Claude Code / Codex 上各项目、各模型的 token 花费分布
- 转录被工具清理后仍想保留完整历史用量记录
- 自托管长期跟踪订阅额度窗口的使用情况

## 场景标签

`LLM 可观测性` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L11: This usage dashboard reads your local Claude Code, Codex and OpenCode transcripts and builds a beautiful dashboard 
> L17: The dashboard shows:

## 星数曲线

```mermaid
xychart-beta
    title "NotAFlightRisk/token-usage-dashboard 星数(近 5 点)"
    x-axis ["2026-11-30", "2026-12-06", "2026-12-07", "2026-12-22", "2026-12-29"]
    y-axis "stars" 13 --> 18
    line [14, 15, 16, 17, 17]
```

2026-11-30 14 → 2026-12-29 17（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `beecbda78b85` · [字段定义](../../DATASET.md)*
