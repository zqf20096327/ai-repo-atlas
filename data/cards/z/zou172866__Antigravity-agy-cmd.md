# zou172866/Antigravity-agy-cmd

⭐ 98 · JavaScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/zou172866/Antigravity-agy-cmd) · 个人维护 · 中文 README

**Antigravity 桌面端/IDE 插件：任务路由与防偷懒守护**

面向 Google Antigravity Desktop/IDE 的守护与自动路由插件：按任务规模路由指令（小改动直通、≥3 文件先出计划待批），Stop-hook 自动重试阻止失败测试下的提前停止；确定性本地钩子拦截假绿测试、弱化断言、可执行 stub 等偷懒行为且不消耗额外配额；重复失败时切换到只读诊断或 Boost 子代理；提供免费档保护与只读计划模式的绕过拦截。安装需 Node.js 20+，提供 PowerShell/Shell 一行安装、离线 ZIP、git clone 与独立规则等多种方式，右侧面板提供实时控制与经验证的自动更新。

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

- Stop-hook 自动重试：失败测试阻止提前停止，直至通过或达到重试上限
- Anti-Shortcut Integrity Guard：本地钩子拦截 || true 等假绿掩蔽，零额外配额
- 按范围自动路由：小任务直通、3+ 文件先计划审批、批量任务走原生工作流
- 免费档保护：默认关闭付费专属命令，阻止 exit_plan_mode 绕过

## 适用场景

- 阻止编码代理在测试未通过时宣称完成
- 免费账户下避免误触付费命令消耗额度
- 大改动前强制生成计划并等待人工批准
- 重复失败时自动切换诊断视角而非盲目重试

## 场景标签

`编码 Agent` `多智能体` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L7: **Guardrail & auto-router plugin for Google Antigravity Desktop / IDE: never stop on failing tests · fresh-perspecti
> L71: Coding agents still announce "all done" on red tests, mask failures with `|| true` or weakened assertions, skip app
> L74: - **Stop-hook auto-retry**: failing tests or builds block early stop and keep the agent fixing until green or the r

## 星数曲线

```mermaid
xychart-beta
    title "zou172866/Antigravity-agy-cmd 星数(近 18 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-21"]
    y-axis "stars" 51 --> 102
    line [55, 66, 72, 74, 75, 78, 82, 84, 86, 89, 90, 92, 95, 94, 96, 97, 98, 98]
```

2026-11-26 55 → 2026-12-21 98（+43）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `b2e2083c3858` · [字段定义](../../DATASET.md)*
