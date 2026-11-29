# lobehub/acceptance

⭐ 108 · JavaScript · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/lobehub/acceptance) · [官网](https://lobehub.com/acceptance) · 组织维护

**为 AI Agent 产出做验收测试：生成检查项并附证据报告**

面向 Agent 开发流程的验收测试工具：用户用自然语言描述预期结果，编码 Agent 将其转化为可观察的检查项，运行真实产品并生成报告，每个检查项附带截图、录像与日志。支持 Web、CLI、Electron、macOS 与 iOS Simulator 五类环境，覆盖暗色主题、多语言小屏、键盘焦点等人工检查点。报告默认本地生成于 .acceptances/ 目录，无需账号；登录 LobeHub 后可发布为团队评审链接，并可将单个检查项退回，历史反馈会进入下一轮。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言描述转为可编辑检查项，Agent 运行真实产品采集证据
- 每个检查项附截图、带章节的录像与日志，支持圈选区域退回
- 覆盖 Web/CLI/Electron/macOS/iOS Simulator 五类表面
- 本地 report.html 无需账号即可评审，登录 LobeHub 可分享

## 适用场景

- 验收 AI Agent 完成的功能改动，查看截图与录像证据
- 团队在设计/产品/工程间共享同一份报告并逐项接受或退回
- 检查暗色模式、多语言 320px 小屏、键盘 Tab 顺序等界面问题

## 场景标签

`模型评测` `浏览器自动化` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L10: Acceptance is open-source acceptance testing for Agents. Your coding agent turns a request into observable checks, 
> L67: Any coding agent that can load skills and drive the surface you want to check. Use it with **LobeHub, OpenClaw, Cla
> L82: Web checks run in a browser, CLI checks in the terminal, and native checks on the desktop or in the iOS Simulator. 

## 星数曲线

```mermaid
xychart-beta
    title "lobehub/acceptance 星数(近 14 点)"
    x-axis ["2026-10-27", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29"]
    y-axis "stars" 29 --> 115
    line [37, 47, 36, 91, 96, 98, 100, 101, 102, 104, 105, 107, 108, 108]
```

2026-10-27 37 → 2026-11-29 108（+71）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `2ca9402bfe74` · [字段定义](../../DATASET.md)*
