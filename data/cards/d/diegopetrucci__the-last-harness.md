# diegopetrucci/the-last-harness

⭐ 40 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/diegopetrucci/the-last-harness) · 个人维护

**基于 Pi 的 coding agent 编排 CLI：与 architect 讨论后自动完成实现**

TLH 是构建在 Pi 之上的开发工作流 harness，围绕 architect 主 agent 组织：用户与 architect 讨论与规划，规划被拆成 ticket 后由 developer/reviewer 等子 agent 自动执行与预审查。提供 architect、rush、product、bug-hunter 四个主 agent 角色，子 agent 每次启动隔离的子会话并受各角色运行时预算约束。默认流程较慢、token 消耗较高，定位为长时间运行的工具。通过 shell 安装脚本分发，安装时校验 SHA-256。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- architect 工作流：规划-批准-ticket 拆分-自动开发-自动审查
- oracle/contrarian/reviewer 跨不同 provider 运行以保证独立第二意见
- 子 agent 首方编排，子会话隔离并按角色设置运行预算
- 支持用户级与项目级 skills/prompts/extensions 自定义

## 适用场景

- 把规划好的开发工作以 ticket 形式交给 agent 自动实现
- 修复 bug 前用只读的 bug-hunter 找根因
- 通过独立 provider 的 oracle/contrarian 获取第二意见

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: `tlh` (The Last Harness) is an opinionated harness built on top of Pi.
> L14: It achieves this via a custom orchestration workflow — you only interface with an architect, whom you engage as a s

## 星数曲线

```mermaid
xychart-beta
    title "diegopetrucci/the-last-harness 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-12-21", "2026-12-22"]
    y-axis "stars" 38 --> 41
    line [40, 39, 40, 40]
```

2026-11-23 40 → 2026-12-22 40（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `740ccaf90306` · [字段定义](../../DATASET.md)*
