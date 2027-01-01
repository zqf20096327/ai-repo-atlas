# jfarcand/mirroir-mcp

⭐ 626 · Swift · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/jfarcand/mirroir-mcp) · [官网](https://mirroir.dev) · 个人维护

**让 MCP agent 通过 iPhone Mirroring 操作真实 iPhone 的 MCP 服务器**

通过 macOS iPhone Mirroring 让 Claude、Codex、Cursor 等 MCP agent 点击、输入、滑动并读取真实 iPhone 屏幕，手机端无需安装任何软件。提供 47 个 MCP 工具、以 SKILL.md 形式的技能生成，以及无 AI 参与的编译回放测试（CI 判定 pass/fail/DRIFT）。屏幕默认由本地 OCR 读取，也可用 agent 的视觉模型。默认只开放 15 个只读工具，支持 blockedApps、kill switch，无遥测。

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

- 47 个 MCP 工具：tap、type、swipe、读屏、listen 与 run_steps
- 探索一次即生成技能，可编译为无模型参与的回放测试
- 默认本地 OCR 读屏，可选 agent 视觉模型
- 只读默认权限、blockedApps、暂停开关与无遥测设计

## 适用场景

- 让 agent 在 iPhone 上代为收发邮件、短信、管理日程
- 在真实 iPhone 上自动化测试 App 登录界面
- 跨 iPhone、浏览器与 HTTP 运行同一场景并给出 DRIFT 判定
- 用 VNC 客户端或浏览器观看并操控手机画面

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
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 432 --> 643
    line [449, 455, 460, 464, 471, 476, 481, 513, 527, 528, 535, 543, 552, 571, 587, 594, 597, 599, 602, 604, 606, 608, 612, 614, 616, 624, 626]
```

2026-12-02 449 → 2027-01-01 626（+177）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `808ac9f8f5c4` · [字段定义](../../DATASET.md)*
