# leeguooooo/iphone-use

⭐ 594 · Rust · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/leeguooooo/iphone-use) · [官网](https://iphone-use.leeguoo.com/en/) · 个人维护 · 中文 README

**让 AI agent 通过 MCP 操作真实 iPhone：读屏、点击、输入**

运行在 macOS 上的 MCP 服务器与守护进程，通过自装的 XCTest runner 驱动真实 iPhone（iOS 15+）：以无障碍树读取屏幕文本、执行点击/输入/滑动，支持 USB 与 Wi-Fi 加密隧道连接。每次操作回报执行结果与是否可重试；完成的任务可存为可回放 flow，回放无需模型调用。同时提供浏览器/ iOS App 人工远程控制、HTTP API、日志读取、录屏、安装 .ipa 等开发测试工具。需 macOS 15+ 与登录 Apple ID 的 Xcode。采用 PolyForm Shield 1.0.0 许可，另有付费配置服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自有 XCTest runner 读屏约 0.1 s，以无障碍树文本而非像素读屏
- 可操作无 API 的任意 app（含禁止截屏的银行支付类 app）
- 任务可存为可回放 flow，一次调用重放且不消耗模型 token
- 同一守护进程提供 MCP 服务器、HTTP API 与人工远程控制三种接入

## 适用场景

- 让 Claude Code/Codex 等 agent 代为操作 iPhone 上的任意 app
- 在真机上运行 app 的登录等测试流程并定位失败步骤
- 通过浏览器或另一台 iPhone 远程控制手机
- 读取手机日志与崩溃报告辅助 iOS 开发调试

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Let AI agents use your real iPhone.
> L6: Claude Code, Codex or any MCP client reads the screen as text, taps, types and swipes in any app, including the ones
> L154: - an **MCP server** for Claude Code, Codex, Claude Desktop, Cursor and other MCP clients;
> L88: One daemon per phone runs on the Mac. It reads the screen as an accessibility tree (text, not pixels), sends taps a

## 星数曲线

```mermaid
xychart-beta
    title "leeguooooo/iphone-use 星数(近 26 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 506 --> 602
    line [514, 521, 525, 529, 531, 530, 531, 533, 537, 539, 542, 545, 546, 552, 554, 557, 561, 565, 574, 576, 578, 584, 586, 587, 590, 594]
```

2026-11-25 514 → 2026-12-24 594（+80）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `3418a4adecac` · [字段定义](../../DATASET.md)*
