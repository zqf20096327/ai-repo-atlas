# lessthanseventy/excessibility

⭐ 43 · Elixir · MIT · 推送 2026-12-03 · [GitHub](https://github.com/lessthanseventy/excessibility) · [官网](https://hexdocs.pm/excessibility) · 个人维护

**Phoenix LiveView 无障碍快照测试库，支持 AI 调试**

面向 Phoenix/LiveView 开发者的 Elixir 测试库：测试中保存渲染 HTML，通过 mix 任务在 Playwright 浏览器中运行 axe-core 扫描，并在测试失败旁报告 WCAG 违规；支持基线对比、review 差异报告与 CI JSON 输出。另提供 mix excessibility.debug 记录测试逐步时间线（事件、assigns、Ecto 查询），该证据可通过 MCP 服务器提供给 agent，并附带 Claude Code skills。需 Elixir 1.18+、Erlang/OTP 27+、LiveView 1.1+，依赖 npm 安装 Playwright 与 axe-core。MIT 许可。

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

- 测试捕获 HTML 快照并经 Playwright 浏览器运行 axe-core 扫描 WCAG 违规
- 基线锁定与 review 差异报告，输出文本或 CI 用的 JSON
- debug 模式记录 LiveView 测试逐步时间线（事件/assigns/查询）与模式分析
- 通过 MCP 服务器（Excessibility.MCP.Server）向 agent 提供调试证据

## 适用场景

- 在 Phoenix 测试中检测 WCAG 无障碍违规
- CI 中对比基线，报告变更新引入的无障碍问题
- 通过 MCP 让 AI agent 读取测试时间线辅助调试

## 场景标签

 · 领域:开发者工具/软件测试

## 证据(README 行号)

> L8: Accessibility snapshot testing for Phoenix. Your tests save the HTML they render; one mix task
> L106: The same evidence is served to an agent over MCP (`Excessibility.MCP.Server`, started with
> L131: MIT © Andrew Moore

## 星数曲线

```mermaid
xychart-beta
    title "lessthanseventy/excessibility 星数(近 4 点)"
    x-axis ["2026-11-08", "2026-11-16", "2026-11-26", "2026-12-08"]
    y-axis "stars" 42 --> 45
    line [43, 44, 43, 43]
```

2026-11-08 43 → 2026-12-08 43（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `eb8fea7cc52a` · [字段定义](../../DATASET.md)*
