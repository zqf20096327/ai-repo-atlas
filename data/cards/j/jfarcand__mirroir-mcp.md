# jfarcand/mirroir-mcp

⭐ 629 · Swift · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/jfarcand/mirroir-mcp) · [官网](https://mirroir.dev) · 个人维护

**让 MCP agent 通过 iPhone Mirroring 操作真实 iPhone**

以 MCP 服务器形式提供的工具，使 Claude、Codex、Cursor 等 agent 通过 macOS 的 iPhone Mirroring 对实体 iPhone 执行点击、输入、滑动与读屏，手机端无需安装任何东西。提供 47 个 MCP 工具、由 agent 探索生成的 SKILL.md 技能、无 AI 参与的编译回放测试（CI 中输出 DRIFT 判定）、跨 iPhone/浏览器/HTTP 的场景执行，以及 VNC/浏览器实时画面。默认只暴露 15 个只读工具，支持 blockedApps、密码不代答、无遥测与暂停开关。需要 macOS 15+ 与通过 iPhone Mirroring 连接的 iPhone，另有菜单栏 Mac 应用。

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

- 47 个 MCP 工具：tap/type/swipe/读屏/听音/批量 run_steps
- agent 探索生成 SKILL.md 技能，可编译为无 LLM 的回放测试
- 本地 OCR 默认读屏，可选 agent 视觉模型
- VNC（RFB 3.3-3.8）与浏览器画面流，支持远程/CI 访问

## 适用场景

- 让 agent 在 Spotify/邮件/提醒事项/日历等已登录应用中代为操作
- 用真实 iPhone 做 App 自动化测试并在 CI 回放
- 让 agent 跨设备驱动手机（MCP Streamable HTTP/VNC）
- 让 agent 玩 iOS 游戏（如 Chess.com 对局）

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L18: Claude, Codex, Cursor or any MCP agent taps, types, swipes and reads your iPhone through macOS iPhone Mirroring, wi
> L72: your agent ──MCP──▶ mirroir ──iPhone Mirroring──▶ your iPhone
> L81: - **Tools.** 47 MCP tools: tap, type, swipe, read the screen, listen, and `run_steps` for a sequence in one call.

## 星数曲线

```mermaid
xychart-beta
    title "jfarcand/mirroir-mcp 星数(近 27 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 438 --> 643
    line [455, 460, 464, 471, 476, 481, 513, 527, 528, 535, 543, 552, 571, 587, 594, 597, 599, 602, 604, 606, 608, 612, 614, 616, 624, 626, 626]
```

2026-12-03 455 → 2027-01-02 626（+171）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `e11471a0c0dd` · [字段定义](../../DATASET.md)*
