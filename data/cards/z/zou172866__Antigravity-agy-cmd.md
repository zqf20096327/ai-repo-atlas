# zou172866/Antigravity-agy-cmd

⭐ 102 · JavaScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/zou172866/Antigravity-agy-cmd) · 个人维护 · 中文 README

**Google Antigravity 的任务路由与守卫插件**

面向 Google Antigravity Desktop/IDE 的插件，在后台按任务规模路由指令：1–2 个文件的小任务直接执行，3 个以上文件或高风险改动先出计划待批准，批处理与多模块任务匹配 swarm/workflow 等原生流程。内置 Stop-hook 自动重试（默认 3 次，可 1–50 或无限），拦截假绿测试掩蔽、弱化断言与零编辑假完成；读-only Plan Mode 下阻止 exit_plan_mode 绕过，付费命令默认关闭。提供右侧 Auto-Router 面板管理更新与设置，支持 Ed25519 签名清单的静默更新与回滚。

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

- 按改动规模路由：小任务直通，大改动先计划后执行
- Stop-hook 自动重试，测试失败阻止提前停止
- 反捷径守卫：拦截 || true 假绿掩蔽与可执行 stub，零额外配额
- 侧边面板一键更新，支持国内镜像与签名校验回滚

## 适用场景

- 防止 coding agent 在测试未通过时宣布完成
- 免费额度账户避免误触付费命令
- 多模块批量改动按计划与子智能体调度执行

## 场景标签

`编码 Agent` `多智能体` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L7: **Guardrail & auto-router plugin for Google Antigravity Desktop / IDE: never stop on failing tests · fresh-perspecti
> L75: - **Scope-aware routing**: small edits run straight through; ≥3 files or risky changes wait for a plan; batch and m
> L34: **Active immediately after reload:** **Free-Tier Protection**, **Auto-Retry (3×)**, and the zero-quota **Anti-Short

## 星数曲线

```mermaid
xychart-beta
    title "zou172866/Antigravity-agy-cmd 星数(近 18 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 73 --> 104
    line [75, 78, 82, 84, 86, 89, 90, 92, 95, 94, 96, 97, 98, 99, 98, 100, 102, 102]
```

2026-12-01 75 → 2026-12-30 102（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `15145aa00d4e` · [字段定义](../../DATASET.md)*
