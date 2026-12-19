# iap/hermes-guide

⭐ 30 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/iap/hermes-guide) · 个人维护

**Hermes Agent 的只读自诊断插件与排障技能集**

面向 Hermes Agent 的独立社区排障工具，包含两部分：一个只读诊断插件（/hermes-doctor 或终端命令 hermes guide），对 config、mcp、skills、hooks、gateway 等 12 个层面做健康检查，输出带稳定 id、影响说明与修复建议的发现项，支持 JSON 机器可读输出；以及一个 skills tap，提供 32 个排障技能（28 个按层面的 diagnosing-* 操作手册、安装指南、配置地图等）。不做配置写入、不自动修复，定位为对内置诊断工具的补充。要求 Hermes >=0.21。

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

- 12 个层面的只读健康检查，exit code 与 JSON status 反映健康状态
- 32 个排障技能：按层面 diagnosing-* 手册 + 安装/配置/插件编写指南
- 发现项带稳定 id、impact、fix，--json 输出供 Agent/脚本解析
- 可选 proactive 模式在会话开始/结束时记录漂移发现

## 适用场景

- Hermes 某个功能不工作时按层面定位问题
- 更新后验证网关、插件与配置是否正常
- 把排障手册装进 Hermes 会话作为参考技能
- 用 JSON 输出把诊断结果接入脚本或上游 issue 报告

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L12: It **complements — never replaces —** Hermes's own diagnostics (`hermes doctor`, `hermes verify`, and the per-surfa
> L14: 1. **A plugin.** `/hermes-doctor` in a session, `hermes guide` in a terminal. Read-only health checks across
> L25: **Who it's for.** A session helping someone who does not read Hermes's source: the

## 星数曲线

```mermaid
xychart-beta
    title "iap/hermes-guide 星数(近 14 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-19"]
    y-axis "stars" 25 --> 33
    line [30, 29, 28, 29, 32, 27, 26, 29, 32, 30, 29, 28, 30, 30]
```

2026-11-20 30 → 2026-12-19 30（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `f6b93eb616f0` · [字段定义](../../DATASET.md)*
