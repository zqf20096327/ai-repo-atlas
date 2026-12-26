# zou172866/Antigravity-agy-cmd

⭐ 100 · JavaScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/zou172866/Antigravity-agy-cmd) · 个人维护 · 中文 README

**给 Antigravity 桌面/IDE 用的护栏与自动路由插件**

面向 Google Antigravity Desktop/IDE 的插件：按任务规模路由（小改动直通、3+ 文件先出计划待批准），Stop-hook 在测试失败时阻止提前停止并自动重试，本地确定性钩子拦截假绿测试、削弱断言、占位桩和零编辑假完成，免费档屏蔽付费命令并阻止绕过 Plan Mode 写盘；对反复失败切换到只读诊断或 Boost 子代理，提供右侧 Auto-Router 面板管理重试上限、账户档位与检查命令。需 Node.js 20+，提供一键安装脚本、离线 ZIP、Git clone 与可选独立 MCP 服务。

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

- Stop-hook 自动重试：测试不过阻止提前停止，重试上限可配（1–50 或无限）
- 零额本地完整性守卫：拦截 || true 等假绿测试与断言削弱
- 范围感知路由：小任务直通，3+ 文件先计划待批准
- 免费档保护：屏蔽付费命令、阻止 exit_plan_mode 绕过

## 适用场景

- 让编码 agent 修完 bug 并在测试变绿前不提前收工
- 免费档 Antigravity 用户防止误触付费命令
- 拦截 agent 假绿测试、削弱断言等取巧行为
- 多模块大批量改动按计划与批准后启动 swarm 工作流

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7: **Guardrail & auto-router plugin for Google Antigravity Desktop / IDE: never stop on failing tests · fresh-perspecti
> L75: - **Scope-aware routing**: small edits run straight through; ≥3 files or risky changes wait for a plan; batch and m

## 星数曲线

```mermaid
xychart-beta
    title "zou172866/Antigravity-agy-cmd 星数(近 19 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 63 --> 102
    line [66, 72, 74, 75, 78, 82, 84, 86, 89, 90, 92, 95, 94, 96, 97, 98, 99, 98, 98]
```

2026-11-27 66 → 2026-12-26 98（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `a37276862d82` · [字段定义](../../DATASET.md)*
