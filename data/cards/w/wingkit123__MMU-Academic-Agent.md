# wingkit123/MMU-Academic-Agent

⭐ 7 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/wingkit123/MMU-Academic-Agent) · [官网](https://wingkit123.github.io/MMU-Academic-Agent/) · 个人维护

**为 MMU 学生把课业门户接入本地 MCP 服务器与 Google 日历**

面向 Multimedia University 学生的本地只读 MCP 服务器与日历同步引擎：从 eBwise（Moodle）和 CLIC（PeopleSoft）抓取课程、作业、考勤、考试与公告数据，经 DPAPI 加密存于本地快照，通过 14 个只读 stdio MCP 工具供 AI 助手查询，并可将截止日期与考试安排幂等同步到 Google Calendar。安全机制包括零密码存储、fail-closed 默认仅返回模拟数据、不可信内容打标防提示注入，仅支持 Windows，无写入工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 14 个只读 MCP 工具覆盖 Moodle 课程/作业/公告与 PeopleSoft 课表/考勤/考试
- DPAPI 加密本地快照，绑定 Windows 用户 SID，密码零存储
- fail-closed 默认仅提供模拟数据，本地真实数据锁定 stdio 拒绝 --http
- Google Calendar 同步带预览与 [MMU-SYNC-KEY] 幂等事件匹配

## 适用场景

- 让 Claude Code 等助手回答'本周有什么作业截止'
- 自动检查各课程考勤是否接近 80% barring 阈值
- 把作业截止和考试安排推送到 Google Calendar 并分层提醒
- 对比两次快照找出新增作业与改期的截止日期

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L3: > **Local-first, read-only, fail-closed MCP server & academic sync engine for Multimedia University (MMU) — bridging
> L77: **MMU Academic Agent** unifies both into a **single local, encrypted, read-only Model Context Protocol (MCP) server
> L118: - **Fail-Closed by Default**: Without explicit opt-in flags, the MCP server only serves synthetic mock data. Local

## 星数曲线

```mermaid
xychart-beta
    title "wingkit123/MMU-Academic-Agent 星数(近 5 点)"
    x-axis ["2026-12-12", "2026-12-16", "2026-12-17", "2026-12-28", "2026-12-31"]
    y-axis "stars" 2 --> 8
    line [3, 5, 6, 7, 7]
```

2026-12-12 3 → 2026-12-31 7（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `b23bee756e48` · [字段定义](../../DATASET.md)*
