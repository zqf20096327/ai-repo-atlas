# william-ricchiuti/OpenCode-goal-plugin

⭐ 293 · JavaScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/william-ricchiuti/OpenCode-goal-plugin) · [官网](https://www.npmjs.com/package/opencode-goal-plugin) · 个人维护

**为 OpenCode 编码代理提供会话级 /goal 循环与独立完成校验的插件**

给 OpenCode（编码代理）添加 /goal 命令：给定目标后，代理每次停止即被送回继续工作，直到其报告完成并说明检查内容、报告阻塞原因，或触及轮次/时间/token/费用上限。目标状态持久化到项目 .opencode/goals/，带追加式事件日志与会话锁；可选 completionAudit 用第二个只读代理读取文件复核完成声明。仅维护模式（bug 与安全修复），OpenCode 2.2.1+ 已内置 /goal。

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

- 会话级 /goal 循环：代理停止即送回继续，支持 pause/resume/edit/sequence 等命令
- 独立完成校验器（completionAudit）：第二个只读代理读取文件后决定是否关闭目标
- turns/time/tokens/cost 四类上限，目标状态文件持久化并可崩溃后恢复
- 一个核心兼容 OpenCode 1 与 2，通过 v2-bridge 翻译两代插件接口

## 适用场景

- 让编码代理持续跑完修测试/迁移类任务直到达成目标
- 多目标排队或后台/前台切换执行
- 需要费用与 token 预算约束的无人值守代理任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: A plugin that adds a `/goal` command to OpenCode, a coding agent. You give it an objective. Each time the agent stop
> L14: > **Maintenance only: bug and security fixes, no new features.** OpenCode has had its own `/goal` since v2.2.1 (202

## 星数曲线

```mermaid
xychart-beta
    title "william-ricchiuti/OpenCode-goal-plugin 星数(近 6 点)"
    x-axis ["2026-12-01", "2026-12-04", "2026-12-05", "2026-12-16", "2026-12-17", "2026-12-31"]
    y-axis "stars" 289 --> 294
    line [291, 290, 291, 292, 293, 293]
```

2026-12-01 291 → 2026-12-31 293（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `41dce5091f57` · [字段定义](../../DATASET.md)*
