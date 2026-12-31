# zou172866/Antigravity-agy-cmd

⭐ 106 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/zou172866/Antigravity-agy-cmd) · 个人维护 · 中文 README

**给 Antigravity 开发者的插件：测试不过不放行、按任务自动路由**

面向 Google Antigravity Desktop/IDE 的插件，在后台为编码 agent 提供守卫与自动路由：按改动规模决定直接执行或先出计划审批；通过 Stop 钩子让失败测试/构建阻止提前结束并自动重试（可设上限）；拦截假绿灯掩码、削弱断言、可执行桩与零编辑假完成；重复失败时切换只读诊断或 Boost 子智能体；右侧 Auto-Router 面板提供模式、档位与更新管理。提供一键安装脚本、离线 ZIP、git clone 与 npx 独立规则等安装方式。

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

- Stop-hook 自动重试：测试不过阻止提前停止，可设 1–50 或无限上限
- Anti-shortcut 完整性守卫：零额外配额拦截假绿灯、弱断言与桩代码
- 按任务规模路由：小改动直通，≥3 文件先出计划等审批
- 免费档保护与付费档 Boost 自动派工（DeepCoder/DeepInvestigator）

## 适用场景

- 让编码 agent 修 bug 时不被失败测试提前中断
- 防止 agent 用 || true 或弱断言伪造测试通过
- 大改动强制先出计划并阻止绕过只读 Plan Mode
- 免费账号避免误触付费专属命令

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: **Guardrail & auto-router plugin for Google Antigravity Desktop / IDE: never stop on failing tests · fresh-perspecti
> L22: Use the pinned installer for **Windows, macOS or Linux on x64 or ARM64**. It selects the matching Go ZIP and verifi
> L73: Coding agents still announce "all done" on red tests, mask failures with `|| true` or weakened assertions, skip app

## 星数曲线

```mermaid
xychart-beta
    title "zou172866/Antigravity-agy-cmd 星数(近 18 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 72 --> 109
    line [75, 78, 82, 84, 86, 89, 90, 92, 95, 94, 96, 97, 98, 99, 98, 100, 102, 106]
```

2026-12-02 75 → 2026-12-31 106（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `fc94969fd131` · [字段定义](../../DATASET.md)*
