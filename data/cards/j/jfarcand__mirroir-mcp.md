# jfarcand/mirroir-mcp

⭐ 608 · Swift · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/jfarcand/mirroir-mcp) · [官网](https://mirroir.dev) · 个人维护

**让 MCP agent 通过 iPhone Mirroring 操作真实 iPhone 的 MCP 服务器**

基于 macOS iPhone Mirroring 的 MCP 服务器，向 Claude、Codex、Cursor 等 MCP 客户端暴露 47 个工具（点击、输入、滑动、读屏、监听、run_steps），手机端无需安装任何东西。探索过的操作可固化为 SKILL.md 技能，并编译为无 LLM 参与的回放用于 CI。默认本地 OCR 读屏，可选模型视觉。默认只开放 15 个只读工具，支持 permissions.json、blockedApps 与 kill switch。通过 npx 或 brew 安装，要求 macOS 15+ 与已连接的 iPhone。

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

- 47 个 MCP 工具驱动真实 iPhone 的点击、输入、滑动与读屏
- 探索生成 SKILL.md 技能，可编译为无模型的回放测试并输出 pass/fail/DRIFT
- 读屏默认走本地 OCR，无需云调用；支持 VNC/RFB 实时查看
- 默认只读工具集与 permissions.json 权限控制

## 适用场景

- 让编码 agent 代我在手机 App 里发消息、建日程、回邮件
- 在 CI 中回放手机端操作流程做回归测试
- 让 agent 在手机上玩游戏或完成跨应用的多步任务

## 场景标签

`OCR` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L18: Claude, Codex, Cursor or any MCP agent taps, types, swipes and reads your iPhone through macOS iPhone Mirroring, wi
> L95: - **Tools.** 47 MCP tools: tap, type, swipe, read the screen, listen, and `run_steps` for a sequence in one call.
> L97: - **Compiled replay.** `mirroir test` replays a skill with no AI in the loop.

## 星数曲线

```mermaid
xychart-beta
    title "jfarcand/mirroir-mcp 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 395 --> 625
    line [414, 424, 425, 430, 435, 440, 449, 455, 460, 464, 471, 476, 481, 513, 527, 528, 535, 543, 552, 571, 587, 594, 597, 599, 602, 604, 606]
```

2026-11-25 414 → 2026-12-24 606（+192）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `26b288ef42ac` · [字段定义](../../DATASET.md)*
