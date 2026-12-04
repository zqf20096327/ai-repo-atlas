# lessthanseventy/excessibility

⭐ 43 · Elixir · MIT · 推送 2026-12-03 · [GitHub](https://github.com/lessthanseventy/excessibility) · [官网](https://hexdocs.pm/excessibility) · 个人维护

**为 Phoenix LiveView 测试提供无障碍快照检测与 AI 友好调试时间线**

Elixir 测试辅助库：测试中用 html_snapshot/2 保存渲染 HTML，mix 任务用 Playwright 浏览器中的 axe-core 扫描每个快照，把 WCAG 违规报告附在测试失败旁；基线对比（review）指出某次变更新引入的问题，输出文本或 JSON 供 CI 使用。mix excessibility.debug 通过 Telemetry 记录 LiveView 测试逐步的事件、assigns 与 Ecto 查询，生成时间线与摘要报告，并可通过 MCP 服务器把同一证据提供给 agent。需 LiveView 1.1+ 与 Igniter。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 测试中捕获 HTML 快照，axe-core 扫描并将 WCAG 违规写入测试失败报告
- 基线 diff 工作流（mix excessibility.review）标出变更新引入的无障碍问题
- debug 模式生成事件/assigns/查询的逐步时间线与模式分析报告
- 内置 MCP 服务器，向 agent 提供调试证据，附 Claude Code skills

## 适用场景

- 为 Phoenix LiveView 项目补充 WCAG 合规的快照测试
- 在 CI 中拦截新引入的无障碍违规
- 让 AI agent 读取测试执行时间线来定位 LiveView 问题

## 场景标签

 · 领域:开发者工具/软件测试

## 证据(README 行号)

> L8: Accessibility snapshot testing for Phoenix. Your tests save the HTML they render; one mix task
> L104: The same evidence is served to an agent over MCP (`Excessibility.MCP.Server`, started with
> L111: package excessibility_storybook adds

## 星数曲线

```mermaid
xychart-beta
    title "lessthanseventy/excessibility 星数(近 4 点)"
    x-axis ["2026-11-01", "2026-11-16", "2026-11-26", "2026-12-04"]
    y-axis "stars" 42 --> 45
    line [43, 44, 43, 43]
```

2026-11-01 43 → 2026-12-04 43（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `5bb3539837a9` · [字段定义](../../DATASET.md)*
