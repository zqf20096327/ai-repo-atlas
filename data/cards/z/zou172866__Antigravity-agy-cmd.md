# zou172866/Antigravity-agy-cmd

⭐ 97 · JavaScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/zou172866/Antigravity-agy-cmd) · 个人维护 · 中文 README

**为 Antigravity 桌面端/IDE 提供护栏与自动路由的插件**

面向 Google Antigravity Desktop/IDE 的插件，为 AI 编码代理提供护栏与任务路由：按任务规模自动路由到计划流程或原生工作流，Stop 钩子在测试失败时阻止提前停止并自动重试至上限；重复失败时切换为只读根因诊断（免费档派只读调查子代理，付费档可自动派 Boost）；只读 Plan Mode 下强制在对话中内联计划并阻止绕过审批。支持免费档配额保护、面板实时调整参数与 SHA-256 自更新。需 Node.js 20+，以 MIT 许可发布。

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

- Stop-hook 自动重试：测试失败时阻止提前停止直至通过或达上限
- 范围感知路由：小改动直通，大改动先出计划等待批准
- 卡壳循环熔断：连续失败转为只读根因诊断，付费档自动派 Boost 子代理
- 免费档保护：付费专属命令默认关闭，主会话顺序执行以节省周配额

## 适用场景

- 让 AI 编码代理修 bug 时防止测试未过就宣布完成
- 免费账户避免误触发付费命令导致任务中断
- 大型多模块改动自动路由到 swarm/工作流并走计划审批

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7: **Guardrail & auto-router plugin for Google Antigravity Desktop / IDE: never stop on failing tests · fresh-perspecti
> L25: **`agy-cmd` puts guardrails around Google Antigravity Desktop / IDE.** Install once and let it watch silently in th

## 星数曲线

```mermaid
xychart-beta
    title "zou172866/Antigravity-agy-cmd 星数(近 16 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 51 --> 101
    line [55, 66, 72, 74, 75, 78, 82, 84, 86, 89, 90, 92, 95, 94, 96, 97]
```

2026-11-26 55 → 2026-12-17 97（+42）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `8dc683bb8a25` · [字段定义](../../DATASET.md)*
