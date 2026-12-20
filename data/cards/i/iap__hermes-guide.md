# iap/hermes-guide

⭐ 31 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/iap/hermes-guide) · 个人维护

**为 Hermes Agent 提供自诊断排障插件与技能集**

独立社区插件，面向使用 Hermes Agent 且不读源码的用户：提供只读健康检查插件（/hermes-doctor、hermes guide），覆盖 config、mcp、skills、hooks 等 12 个面，不写配置、不自动修复；另以 skills tap 形式提供 32 个排障技能（安装指南、配置地图、28 个逐面 diagnosing-* 手册）。每个发现带稳定 id、impact 与 fix，支持 --json 机读输出与主动模式日志。要求 Hermes >=0.21，通过插件目录或 git clone 安装。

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

- 只读健康检查覆盖 config/mcp/skills/hooks 等 12 个面
- 32 个排障技能，含逐面 diagnosing-* 手册与症状分诊路由
- 发现带稳定 id/impact/fix，支持 --json 机读输出
- 检查不执行写入，hooks 默认仅读取配置，--deep 才执行

## 适用场景

- 会话中报告异常时自动路由到对应排障手册
- 排查 Hermes 配置、MCP、hooks、插件加载等故障
- 更新后验证与清理 Hermes 环境
- 向维护者提交含环境细节的可行动报告

## 场景标签

 · 领域:开发运维/诊断工具

## 证据(README 行号)

> L14: 1. **A plugin.** `/hermes-doctor` in a session, `hermes guide` in a terminal. Read-only health checks across
> L59: Requires Hermes `>=0.21` — declared as `requires_hermes` in `plugin.yaml` and

## 星数曲线

```mermaid
xychart-beta
    title "iap/hermes-guide 星数(近 13 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-20"]
    y-axis "stars" 25 --> 33
    line [29, 28, 29, 32, 27, 26, 29, 32, 30, 29, 28, 30, 31]
```

2026-11-21 29 → 2026-12-20 31（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `71139cb4460e` · [字段定义](../../DATASET.md)*
