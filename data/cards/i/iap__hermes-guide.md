# iap/hermes-guide

⭐ 35 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/iap/hermes-guide) · 个人维护

**Hermes Agent 用户的自诊断与故障排查插件及技能集**

面向 Hermes Agent 的独立社区插件，提供两部分：一个只读健康检查插件（检查 config、mcp、skills、hooks 等 13 个范围，无配置写入、无自动修复），以及一个可选的技能源（skills tap），内含 32 个排查技能（安装指南、配置地图、28 个按范围排查手册等）。检查结果附带稳定 id、影响与修复路径，支持 --json 机器可读输出与退出码约定。需 Hermes >=0.21，不读取源码的用户可用其在上游修复前完成分诊。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨 13 个范围的只读健康检查（/hermes-doctor、hermes guide）
- 32 个排查技能：安装指南、配置地图、28 个 diagnosing-* 手册
- --json 输出 schema 2 的机器可读诊断文档，供 agent 与脚本解析
- router skill 将 'something is wrong' 报告路由到对应排查手册

## 适用场景

- Hermes 更新后验证网关、插件迁移与健康状态
- MCP 服务器连不上或 hooks 不触发时按手册定位原因
- 向维护者提交包含环境信息的缺陷报告

## 场景标签

 · 领域:AI Agent 工具/诊断运维

## 证据(README 行号)

> L7: Hermes usage and self-diagnosis guide for Hermes Agent.
> L14: 1. **A plugin.** `/hermes-doctor` in a session, `hermes guide` in a terminal. Read-only health checks across

## 星数曲线

```mermaid
xychart-beta
    title "iap/hermes-guide 星数(近 15 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 25 --> 36
    line [28, 29, 32, 27, 26, 29, 32, 30, 29, 28, 30, 31, 30, 33, 35]
```

2026-11-24 28 → 2026-12-23 35（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `a1950a0c8dc5` · [字段定义](../../DATASET.md)*
