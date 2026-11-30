# jfarcand/mirroir-mcp

⭐ 440 · Swift · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/jfarcand/mirroir-mcp) · [官网](https://mirroir.dev) · 个人维护

**让 AI agent 通过 macOS iPhone Mirroring 操作真实 iPhone 的 MCP 服务器**

以 MCP 服务器形式提供 45 个工具（tap/type/swipe/读屏/listen/launch/run_steps），使 Claude Code、Codex、Cursor 等支持 MCP 的客户端可驱动 iPhone Mirroring 中的真实 iPhone，无需开发者模式、Xcode 或越狱。探索结果可固化为 SKILL.md 技能并编译为无 LLM 的确定性回放，可在 CI 运行并输出 pass/fail/DRIFT 判定。读屏支持本地 OCR 与 AI 视觉两种模式；默认只暴露 14 个只读工具，权限与拦截应用可在 permissions.json 配置。要求 macOS 15+ 与 iPhone Mirroring。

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

- 45 个 MCP 工具驱动真实 iPhone，无开发者模式/Xcode/越狱要求
- 探索可编译为无 LLM 回放（mirroir test），无 token、可在 CI 运行，含 DRIFT（exit 65）判定
- 读屏双模式：Apple Vision OCR + 端上 YOLO 图标检测（默认），可切 AI 视觉
- 默认只读 14 工具 + blockedApps + kill switch 的安全设计

## 适用场景

- 让 coding agent 在我的真实 iPhone 上跨应用完成事务（如建播放列表、记清单）
- 把 agent 操作录成技能并编译为 CI 回归测试
- 在真实手机上自动化测试登录界面等移动端流程
- 让 agent 玩 Chess.com 等手机游戏

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L11: jfarcand/mirroir-mcp MCP server
> L28: No Developer Mode, no Xcode, nothing installed on the phone. mirroir-mcp drives your iPhone through macOS iPhone Mi
> L72: - **Tools.** 45 MCP tools: tap, type, swipe, read the screen, listen, launch, and `run_steps` to repeat a sequence 

## 星数曲线

```mermaid
xychart-beta
    title "jfarcand/mirroir-mcp 星数(近 26 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 250 --> 457
    line [268, 269, 270, 271, 272, 273, 267, 285, 289, 291, 296, 297, 298, 333, 362, 376, 385, 394, 398, 403, 414, 424, 425, 430, 435, 440]
```

2026-10-28 268 → 2026-11-30 440（+172）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `4dfec9a9a976` · [字段定义](../../DATASET.md)*
