# leeguooooo/iphone-use

⭐ 595 · Rust · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/leeguooooo/iphone-use) · [官网](https://iphone-use.leeguoo.com/en/) · 个人维护 · 中文 README

**让 AI agent 通过 MCP 操作真实 iPhone 的 macOS 工具**

在 Mac 上运行守护进程，通过自有 XCTest runner 以无障碍树（文本）读取 iPhone 屏幕，执行点击、输入、滑动，支持 USB 与 Wi-Fi 加密隧道连接，覆盖无 API 的任意应用。以 MCP server、HTTP API 与人工远程控制三种形式提供同一控制能力；完成的任务可保存为无模型、无 token 消耗的可回放 flow。要求 macOS 15+ 与 Xcode、iPhone iOS 15+ 并开启开发者模式；提供应用封禁与动作次数上限等安全限制。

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

- 自有 XCTest runner 读屏约 0.1 s，以无障碍树文本而非像素读取屏幕
- 任务可录制为可回放 flow，回放不需要模型与 token
- 同时提供 MCP server、HTTP API（/agent/*）与浏览器/iOS 远程控制
- 银行类防截屏应用以元素线框呈现并可继续操作

## 适用场景

- 让 Claude Code/Codex 等 agent 在真实 iPhone 上完成读屏、点击、输入任务
- 自动化测试自己开发的 iOS 应用登录流程并定位失败步骤
- 通过浏览器或另一台 iPhone 远程控制手机
- 批量采集应用内页面数据并确认是否读到列表末尾

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L77: One daemon per phone runs on the Mac. It reads the screen as an accessibility tree (text, not pixels), sends taps a
> L148: - an **MCP server** for Claude Code, Codex, Claude Desktop, Cursor and other MCP clients;
> L5:  Let AI agents use your real iPhone.

## 星数曲线

```mermaid
xychart-beta
    title "leeguooooo/iphone-use 星数(近 26 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 514 --> 602
    line [521, 525, 529, 531, 530, 531, 533, 537, 539, 542, 545, 546, 552, 554, 557, 561, 565, 574, 576, 578, 584, 586, 587, 590, 594, 595]
```

2026-11-26 521 → 2026-12-25 595（+74）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `ad56fd9b32f9` · [字段定义](../../DATASET.md)*
