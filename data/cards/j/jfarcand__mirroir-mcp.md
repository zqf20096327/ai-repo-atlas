# jfarcand/mirroir-mcp

⭐ 594 · Swift · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/jfarcand/mirroir-mcp) · [官网](https://mirroir.dev) · 个人维护

**让 MCP agent 通过 iPhone Mirroring 操控真实 iPhone 的服务器**

一个 MCP 服务器，运行在 macOS 15+ 上，借助系统自带的 iPhone Mirroring 让 Claude、Codex、Cursor 等 MCP 客户端对真实 iPhone 执行点击、输入、滑动和读屏，手机端无需安装任何东西。提供 47 个 MCP 工具，默认仅暴露 15 个只读工具，读屏默认走本地 OCR；agent 的探索可固化为 SKILL.md 技能并编译为不依赖模型的回放用于 CI。默认无遥测，含密码不代输与 kill switch 等安全机制；另有 2027 年 1 月上线的远程 Relay 功能。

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

- 47 个 MCP 工具（tap/type/swipe/读屏/listen/run_steps），默认只开放 15 个只读工具
- 探索固化为 SKILL.md，编译为无模型回放，输出 pass/fail/DRIFT 供 CI 使用
- 读屏默认本地 OCR，可选 agent 视觉模型
- 标准 VNC（RFB 3.3–3.8）实时查看器，浏览器与 VNC 客户端均可接入

## 适用场景

- 让 agent 在已登录的真实手机应用上代做日常事务（邮件/提醒/日程/发帖）
- 在 CI 中对登录页等界面做自动化测试
- 跨 iPhone、浏览器与 HTTP 跑同一场景并检测行为漂移
- 从远程网络通过浏览器查看并控制自己的手机

## 场景标签

`GUI 自动化` `OCR` · 领域:效率与自动化

## 证据(README 行号)

> L18: Claude, Codex, Cursor or any MCP agent taps, types, swipes and reads your iPhone through macOS iPhone Mirroring, wi
> L60: your agent ──MCP──▶ mirroir ──iPhone Mirroring──▶ your iPhone
> L94: - **Tools.** 47 MCP tools: tap, type, swipe, read the screen, listen, and `run_steps` for a sequence in one call.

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `99a34256fd9b` · [字段定义](../../DATASET.md)*
