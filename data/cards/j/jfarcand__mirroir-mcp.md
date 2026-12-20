# jfarcand/mirroir-mcp

⭐ 597 · Swift · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/jfarcand/mirroir-mcp) · [官网](https://mirroir.dev) · 个人维护

**MCP 服务器：让 agent 通过 iPhone Mirroring 操作真实 iPhone**

一个 MCP 服务器，使 Claude、Codex、Cursor 等任意 MCP 客户端能对真实 iPhone 执行点击、输入、滑动与屏幕读取，通路为 macOS iPhone Mirroring，手机上无需安装任何东西。核心机制：47 个 MCP 工具、agent 探索生成 SKILL.md 技能、技能可编译为不含 LLM 的回放用于 CI（pass/fail/DRIFT）；屏幕默认由本地 OCR 读取，也可用 agent 的视觉模型。提供 npx 与 brew 安装，要求 macOS 15+ 和已连接 iPhone Mirroring 的 iPhone。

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

- 47 个 MCP 工具：tap、type、swipe、读屏、listen 与 run_steps
- agent 探索生成 SKILL.md 技能，可编译为无 LLM 的回放供 CI 使用
- 只读工具默认开放，权限经 permissions.json 控制，含 kill switch
- 支持 MCP Streamable HTTP 分享给其他机器，及 VNC/RFB live viewer

## 适用场景

- 让 agent 在我的 iPhone 上操作 Spotify、邮件、日历等已登录应用
- 用 agent 对 Expo Go 里的登录页做自动化测试
- 在 CI 任务里远程调用 run_steps 操作手机
- 把 iPhone 画面通过浏览器 viewer 分享给无法连 MCP 的客户端

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L18: Claude, Codex, Cursor or any MCP agent taps, types, swipes and reads your iPhone through macOS iPhone Mirroring, wi
> L94: - **Tools.** 47 MCP tools: tap, type, swipe, read the screen, listen, and `run_steps` for a sequence in one call.

## 星数曲线

```mermaid
xychart-beta
    title "jfarcand/mirroir-mcp 星数(近 26 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 374 --> 617
    line [394, 398, 403, 414, 424, 425, 430, 435, 440, 449, 455, 460, 464, 471, 476, 481, 513, 527, 528, 535, 543, 552, 571, 587, 594, 597]
```

2026-11-21 394 → 2026-12-20 597（+203）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `497f9fc2f6b3` · [字段定义](../../DATASET.md)*
