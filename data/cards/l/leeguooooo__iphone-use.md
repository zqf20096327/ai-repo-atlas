# leeguooooo/iphone-use

⭐ 609 · Rust · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/leeguooooo/iphone-use) · [官网](https://iphone-use.leeguoo.com/en/) · 个人维护 · 中文 README

**让 AI agent 经 MCP 操作真实 iPhone 的 macOS 工具**

在 Mac 上运行守护进程，通过自带 XCTest runner 以无障碍树文本读取 iPhone 屏幕，并执行点击、输入、滑动等操作，支持 USB 与 Wi-Fi 连接，覆盖无 API 的应用（如银行类截屏受限应用）。以 MCP server、HTTP API 与人工远程控制（浏览器 H.264 画面、iOS 遥控应用）三种形式提供；完成的任务可保存为无模型无 token 的可回放 flow。要求 macOS 15+、Xcode、iOS 15+ 手机，首次经 USB 配置。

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

- 自有 XCTest runner，读屏约 0.1 s，操作后校验屏幕已稳定
- 以无障碍树文本读屏，适用于无 API 应用与防截屏应用（线框视图）
- 任务可回放为 flow，一次调用重放且不调用模型
- 同时提供 MCP server、HTTP API 与面向人工的浏览器/iOS 远程控制

## 适用场景

- 让 Claude Code/Codex 等 agent 代为操作真实 iPhone 完成读屏与操作任务
- 对自有 iOS 应用在真机上执行可回放的测试流程
- 从浏览器或另一台 iPhone 远程控制手机屏幕

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L80: One daemon per phone runs on the Mac. It reads the screen as an accessibility tree (text, not pixels), sends taps a
> L154: - an **MCP server** for Claude Code, Codex, Claude Desktop, Cursor and other MCP clients;
> L5:  Let AI agents use your real iPhone.

## 星数曲线

```mermaid
xychart-beta
    title "leeguooooo/iphone-use 星数(近 26 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 524 --> 616
    line [531, 533, 537, 539, 542, 545, 546, 552, 554, 557, 561, 565, 574, 576, 578, 584, 586, 587, 590, 594, 595, 598, 599, 600, 605, 609]
```

2026-12-02 531 → 2027-01-01 609（+78）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `9610cdf644f8` · [字段定义](../../DATASET.md)*
