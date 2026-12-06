# zou172866/Antigravity-agy-cmd

⭐ 86 · JavaScript · 推送 2026-12-05 · [GitHub](https://github.com/zou172866/Antigravity-agy-cmd) · 个人维护 · 中文 README

**Google Antigravity 插件：任务路由与守护规则，防止 agent 提前停止**

为 Google Antigravity Desktop/IDE 提供守护规则与自动路由的插件。按任务规模分流处理（小改动直通、大改动先出计划待批准），通过 Stop-hook 在测试或构建失败时阻止 agent 提前停止并自动重试，重试次数耗尽后转入只读排查；针对免费账户限制付费命令默认关闭、顺序执行以保护配额。提供右侧 Sidecar 面板调节重试上限、测试门禁与账户档位，支持 SHA-256 校验自更新，并提供 CLI 查询与配置命令。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Stop-hook 自动重试：测试失败时阻止提前停止，直至通过或到达重试上限
- 按任务规模自动路由：小改动直通、3+ 文件改动先出计划待批准
- 免费档保护：付费命令默认关闭，顺序运行主会话以保护周配额
- Sidecar 面板实时调整重试上限/测试门禁/账户档位，SHA-256 校验自更新

## 适用场景

- 让 Antigravity agent 修改代码时不在测试失败状态下提前收工
- 免费账户避免误触付费 slash 命令导致任务中途崩溃
- 批量/多模块改动按模板编排 /swarm 多智能体执行

## 场景标签

`多智能体` `工作流自动化` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L20: **`agy-cmd` puts guardrails around Google Antigravity Desktop / IDE.** Install once and let it watch silently in th
> L22: - **Scope-aware routing**: small edits run straight through, bigger changes ask for a plan first, and batch or mult
> L110: - **Plan and quota**: Google restricts `/boost` and `/teamwork` to paid tiers, while `/swarm` and `/run-workflow` 

## 星数曲线

```mermaid
xychart-beta
    title "zou172866/Antigravity-agy-cmd 星数(近 9 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 52 --> 89
    line [55, 66, 72, 74, 75, 78, 82, 84, 86]
```

2026-11-26 55 → 2026-12-06 86（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `e1272ea4ead8` · [字段定义](../../DATASET.md)*
