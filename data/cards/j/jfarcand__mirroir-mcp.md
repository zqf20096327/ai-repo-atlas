# jfarcand/mirroir-mcp

⭐ 587 · Swift · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/jfarcand/mirroir-mcp) · [官网](https://mirroir.dev) · 个人维护

**MCP 服务器：让 agent 通过 iPhone Mirroring 操控真实 iPhone**

基于 macOS iPhone Mirroring 的 MCP 服务器：Claude、Codex、Cursor 或任何 MCP agent 可在真实 iPhone 上点击、输入、滑动并读取屏幕，复用手机上已登录的应用，手机端无需安装任何东西。提供 47 个 MCP 工具与技能生成机制，探索产生的 SKILL.md 可编译为无需模型参与的重放脚本用于 CI。默认仅暴露 14 个只读工具，经 permissions.json 放开；默认本地 OCR 读屏。要求 macOS 15 及以上。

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

- 47 个 MCP 工具：tap、type、swipe、读屏、listen、run_steps
- 探索生成 SKILL.md 技能，可编译为无 LLM 参与的重放用于 CI
- 只读默认、blockedApps、kill switch 等安全机制
- 支持 VNC（RFB 3.3–3.8）与浏览器实时查看及操控

## 适用场景

- 让 agent 代为完成发消息、回邮件、建日程等手机应用操作
- 在真实 iPhone 上自动化测试移动应用界面
- 跨 iPhone/浏览器/HTTP 的一致性测试并输出 DRIFT 判定

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L18: Claude, Codex, Cursor or any MCP agent taps, types, swipes and reads your iPhone through macOS iPhone Mirroring, wi
> L60: your agent ──MCP──▶ mirroir ──iPhone Mirroring──▶ your iPhone

## 星数曲线

```mermaid
xychart-beta
    title "jfarcand/mirroir-mcp 星数(近 26 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 342 --> 591
    line [362, 376, 385, 394, 398, 403, 414, 424, 425, 430, 435, 440, 449, 455, 460, 464, 471, 476, 481, 513, 527, 528, 535, 543, 552, 571]
```

2026-11-18 362 → 2026-12-17 571（+209）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `6b2d4406a06d` · [字段定义](../../DATASET.md)*
