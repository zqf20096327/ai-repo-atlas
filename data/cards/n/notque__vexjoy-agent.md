# notque/vexjoy-agent

⭐ 458 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/notque/vexjoy-agent) · [官网](https://vexjoy.com) · 个人维护

**给 AI 编码 CLI 的技能路由与安全门工具包**

为 Claude Code、Codex 等 AI 编码 CLI 提供的前置路由层：`/do` 读取实时技能清单，将自然语言请求分类并分派到 37 个技能、18 条流水线，配合 48 个钩子在提交、推送、PR 合并等动作上设置阻断门；可选 `/d` 借助 TypeSafe Jev 做意图一致性校验，`/prompt` 将模糊请求编译为任务契约。安装脚本将技能、钩子写入各 CLI 的运行时目录，覆盖 7 个 CLI，分 Tier 1/Tier 2 支持级别。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- `/do` 路由器读取实时技能清单并自动加载匹配技能与验证门
- 硬钩子阻断：main/master 直接提交、未审查推送、CI 未通过合并等
- 可选 Jev 意图校验门 `/d` 与意图对齐收据统计脚本
- 支持 7 个 AI 编码 CLI，含安装器 --target/--uninstall 等选项

## 适用场景

- 让 AI 编码 CLI 在改代码前自动加载领域技能与验证流程
- 防止 AI 未经审查直接提交、推送或合并 PR
- 对模糊需求先生成任务契约再执行

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L7: AI coding CLIs fail in three predictable ways when left on autopilot: they ignore passive skill catalogs, cut verifi
> L9: 37 skills, 18 pipelines, 48 hooks, 192 scripts. Works across Claude Code (`/do`), Antigravity CLI (`/do`), Codex (`$

## 星数曲线

```mermaid
xychart-beta
    title "notque/vexjoy-agent 星数(近 9 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-13", "2026-12-19", "2026-12-21", "2026-12-26", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 451 --> 460
    line [452, 453, 454, 455, 457, 458, 459, 458, 458]
```

2026-12-04 452 → 2027-01-02 458（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `4b3016de018d` · [字段定义](../../DATASET.md)*
