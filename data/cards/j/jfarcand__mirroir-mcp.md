# jfarcand/mirroir-mcp

⭐ 587 · Swift · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/jfarcand/mirroir-mcp) · [官网](https://mirroir.dev) · 个人维护

**让 MCP agent 通过 iPhone Mirroring 操作真实 iPhone 的 MCP 服务器**

面向 Claude、Codex、Cursor 等 MCP 客户端的 MCP 服务器：通过 macOS iPhone Mirroring 驱动真实 iPhone，提供 47 个工具（tap/type/swipe/读屏/听音/run_steps），手机端无需安装任何东西。探索过程可由 generate_skill 固化为 Markdown 技能，技能编译为无模型参与的回放用于 CI 测试（pass/fail/DRIFT）。默认只读、权限白名单、无遥测、可即时暂停；读屏默认用本地 OCR，也可换 agent 的视觉模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 47 个 MCP 工具驱动 iPhone：点按、输入、滑动、读屏、监听
- 探索固化为 SKILL.md 技能，编译为无 LLM 的回放跑 CI（DRIFT 判定）
- 默认只读 15 个工具，permissions.json 与 blockedApps 控制权限
- 支持 VNC 协议与浏览器串流，供无法直连 MCP 的客户端使用

## 适用场景

- 让编码 agent 代我在 iPhone 上操作 Spotify、邮件、日历等应用
- 对 iOS 应用登录页等界面做自动化测试并产出 DRIFT 报告
- 一个场景横跨 iPhone、浏览器与 HTTP 的自动化执行

## 场景标签

`编码 Agent` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L18: Claude, Codex, Cursor or any MCP agent taps, types, swipes and reads your iPhone through macOS iPhone Mirroring, wi
> L57: ## How it works
> L69: - **Tools.** 47 MCP tools: tap, type, swipe, read the screen, listen, and `run_steps` for a sequence in one call.

## 星数曲线

```mermaid
xychart-beta
    title "jfarcand/mirroir-mcp 星数(近 26 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 355 --> 608
    line [376, 385, 394, 398, 403, 414, 424, 425, 430, 435, 440, 449, 455, 460, 464, 471, 476, 481, 513, 527, 528, 535, 543, 552, 571, 587]
```

2026-11-19 376 → 2026-12-18 587（+211）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `8e7d682f7929` · [字段定义](../../DATASET.md)*
