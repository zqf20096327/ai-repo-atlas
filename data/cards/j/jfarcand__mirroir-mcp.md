# jfarcand/mirroir-mcp

⭐ 602 · Swift · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/jfarcand/mirroir-mcp) · [官网](https://mirroir.dev) · 个人维护

**通过 MCP 让 AI agent 操作真实 iPhone 的服务器**

基于 macOS iPhone Mirroring 的 MCP 服务器，使 Claude、Codex、Cursor 等 MCP 客户端能在真实 iPhone 上点击、输入、滑动并读取屏幕，手机端无需安装任何软件。提供 47 个 MCP 工具，探索过程可沉淀为 SKILL.md 技能，并编译为不含 LLM 的重放用于 CI 测试（含 DRIFT 判定）。屏幕默认由本地 OCR 读取。默认仅暴露 15 个只读工具，通过 permissions.json 控权；支持 kill switch 与无遥测声明。另计划于 2027 年 1 月推出 relay 远程访问功能（beta 候补名单）。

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

- 47 个 MCP 工具：tap、type、swipe、读屏、listen 及批量 run_steps
- 探索→SKILL.md 技能→无模型编译重放（mirroir test，CI 产出 pass/fail/DRIFT）
- 默认只读 15 工具、permissions.json 白名单、blockedApps 与 kill switch
- 支持标准 VNC/RFB 协议的实时查看，浏览器 agent 亦可驱动

## 适用场景

- 让 agent 在 iPhone 上代发消息、整理日程与邮件
- 为移动应用编写并重放 UI 测试场景
- 从 CI 任务或远程机器访问本地 iPhone

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L18: Claude, Codex, Cursor or any MCP agent taps, types, swipes and reads your iPhone through macOS iPhone Mirroring, wi
> L95: - **Tools.** 47 MCP tools: tap, type, swipe, read the screen, listen, and `run_steps` for a sequence in one call.

## 星数曲线

```mermaid
xychart-beta
    title "jfarcand/mirroir-mcp 星数(近 26 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 384 --> 621
    line [403, 414, 424, 425, 430, 435, 440, 449, 455, 460, 464, 471, 476, 481, 513, 527, 528, 535, 543, 552, 571, 587, 594, 597, 599, 602]
```

2026-11-23 403 → 2026-12-22 602（+199）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `b5d097b47d9c` · [字段定义](../../DATASET.md)*
