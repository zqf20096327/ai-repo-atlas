# zou172866/Antigravity-agy-cmd

⭐ 102 · JavaScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/zou172866/Antigravity-agy-cmd) · 个人维护 · 中文 README

**Antigravity 编码 agent 的护栏与自动路由插件**

面向 Google Antigravity Desktop/IDE 的后台插件：按任务规模路由内置指令，小改动直通、3 文件以上先出计划待批准；Stop 钩子在测试失败时自动重试直至通过或达到次数上限；本地确定性钩子拦截伪造测试通过、弱化断言、可执行桩与零编辑假完成；提供右侧 Auto-Router 面板管理重试上限、账户档位与 Boost 派工。安装器覆盖 Windows/macOS/Linux x64 与 ARM64，支持面板内更新、CN 镜像与 Ed25519 签名校验回滚。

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

- Stop 钩子自动重试：测试失败阻止提前停止，直至通过或达到重试上限
- Anti-Shortcut Integrity Guard 以本地钩子零额外配额拦截伪造通过等捷径行为
- 按改动规模路由：≥3 文件或高风险改动先出计划等待批准
- 右侧 sidecar 面板提供重试上限、账户档位、更新渠道等实时控制

## 适用场景

- 让编码 agent 修 bug 时不因测试失败提前宣布完成
- 多文件改动强制先出计划再执行
- 免费档账户避免误触付费命令

## 场景标签

`编码 Agent` `代码审查` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7: **Guardrail & auto-router plugin for Google Antigravity Desktop / IDE: never stop on failing tests · fresh-perspecti
> L34: **Active immediately after reload:** **Free-Tier Protection**, **Auto-Retry (3×)**, and the zero-quota **Anti-Short
> L73: Coding agents still announce "all done" on red tests, mask failures with `|| true` or weakened assertions, skip app

## 星数曲线

```mermaid
xychart-beta
    title "zou172866/Antigravity-agy-cmd 星数(近 18 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28"]
    y-axis "stars" 72 --> 104
    line [74, 75, 78, 82, 84, 86, 89, 90, 92, 95, 94, 96, 97, 98, 99, 98, 100, 102]
```

2026-11-29 74 → 2026-12-28 102（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `550119df9fc1` · [字段定义](../../DATASET.md)*
