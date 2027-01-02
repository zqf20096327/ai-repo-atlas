# iap/hermes-guide

⭐ 54 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/iap/hermes-guide) · 个人维护

**Hermes Agent 的社区自诊断与健康检查插件**

为 Hermes Agent 提供自诊断与故障排查的社区插件，独立于 Hermes 核心、只读不写配置。包含两部分：插件本体提供 /hermes-doctor 会话命令与 hermes guide 终端命令，对 config、mcp、hooks、skills 等十四个面做确定性健康检查，输出带 id/impact/fix 的发现与 JSON 机器可读结果；另有可选的 skills tap，提供 32 个排查技能（含各 surface 的 diagnosing-* 手册与安装/配置/插件编写指南）。面向不阅读 Hermes 源码的用户，帮助在会话中分流问题。要求 Hermes >=0.21。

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

- 14 个面的只读健康检查，hooks 检查默认进程内不执行任何内容，--deep 才运行
- 32 个 troubleshooting skills 经独立 tap 安装，含 28 个 per-surface 排查手册
- 机器可读输出：hermes guide mcp --json 输出单一 JSON 文档，带稳定 finding id 与退出码约定
- 可选 proactive 模式在会话开始/结束时记录 drift findings

## 适用场景

- Hermes 会话中出现异常时做只读体检并分流到对应排查手册
- 排查 MCP、hooks、providers、voice 等单一 surface 的故障
- 以 JSON 结果供 agent 或脚本消费，做机器可读诊断
- Hermes 更新后验证并清理（hermes-post-update）

## 场景标签

 · 领域:LLM Agent 基础设施/诊断工具

## 证据(README 行号)

> L7: Hermes usage and self-diagnosis guide for Hermes Agent.
> L14: 1. **A plugin.** `/hermes-doctor` in a session, `hermes guide` in a terminal. Read-only health checks across
> L18: **Thirty-two troubleshooting skills** — one install guide, one configuration map, twenty-eight per-surface `diagnos

## 星数曲线

```mermaid
xychart-beta
    title "iap/hermes-guide 星数(近 15 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 26 --> 56
    line [32, 30, 29, 28, 30, 31, 30, 33, 35, 36, 40, 41, 51, 54, 54]
```

2026-12-03 32 → 2027-01-02 54（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `dd8a1556f578` · [字段定义](../../DATASET.md)*
