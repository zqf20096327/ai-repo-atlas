# jfarcand/mirroir-mcp

⭐ 626 · Swift · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/jfarcand/mirroir-mcp) · [官网](https://mirroir.dev) · 个人维护

**让 MCP agent 通过 iPhone Mirroring 操作真实 iPhone 的 MCP 服务器**

基于 macOS iPhone Mirroring 的 MCP 服务器：agent（Claude、Codex、Cursor 等 MCP 客户端）可在真机上执行点按、输入、滑动、读屏等操作，手机端无需安装任何东西。提供 47 个 MCP 工具、技能生成（generate_skill 写 SKILL.md）、可编译为无 AI 参与的回放用于 CI 测试（含 DRIFT 判定），默认本地 OCR 读屏或使用 agent 视觉模型。安全机制包括默认只读 15 个工具、permissions.json 权限控制、密码提示不响应与 kill switch。通过 npx 或 brew 安装，要求 macOS 15+。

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

- 47 个 MCP 工具：点按、输入、滑动、读屏、监听与 run_steps 批量调用
- 探索生成技能（SKILL.md），可编译为无 LLM 的回放用于 CI 测试
- 默认只读模式与 permissions.json、blockedApps 权限控制
- 标准 VNC 协议（RFB 3.3-3.8）实时查看器，供浏览器或 VNC 客户端接入

## 适用场景

- 让 coding agent 代为操作手机上的应用：发消息、建日程、整理邮件
- 对 iOS 应用登录界面等做自动化测试并在 CI 中回放
- 跨 iPhone、浏览器与 HTTP 的场景测试并得到 DRIFT 判定
- 从 CI 任务或另一台 Mac 远程驱动手机（经 Relay）

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L18: Claude, Codex, Cursor or any MCP agent taps, types, swipes and reads your iPhone through macOS iPhone Mirroring, wi
> L60: your agent ──MCP──▶ mirroir ──iPhone Mirroring──▶ your iPhone
> L95: - **Tools.** 47 MCP tools: tap, type, swipe, read the screen, listen, and `run_steps` for a sequence in one call.

## 星数曲线

```mermaid
xychart-beta
    title "jfarcand/mirroir-mcp 星数(近 27 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 432 --> 643
    line [449, 455, 460, 464, 471, 476, 481, 513, 527, 528, 535, 543, 552, 571, 587, 594, 597, 599, 602, 604, 606, 608, 612, 614, 616, 624, 626]
```

2026-12-02 449 → 2027-01-01 626（+177）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `a9f22645127f` · [字段定义](../../DATASET.md)*
