# keyute/kopi

⭐ 13 · Go · MIT · 推送 2026-12-30 · [GitHub](https://github.com/keyute/kopi) · [官网](https://blow.sg/blog/kopi) · 个人维护

**开发者在终端运行的 Go 单二进制编码 Agent**

Kopi 是一个用 Go 编写、单二进制分发的终端编码 Agent，基于 PiG 构建，提供 subagents、workflows、权限规则与操作系统级 sandbox。启动后先选择模型提供方登录（检测到环境中的 API key 可跳过），会话默认进入 plan 模式，Shift+Tab 或 /execute 切换到 execute 模式；执行 Bash 前有审批对话框与分类器。支持 print 模式单次执行提示词（如 kopi -p），可配置 config.json、键绑定、主题、MCP 服务器、AGENTS.md 与技能。macOS/Linux 可通过 Homebrew 安装或源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制 Go 终端编码 Agent，默认 plan 模式、动作前审批
- OS 级 sandbox 沙箱执行 Bash（macOS/Linux 策略分别源自 Codex 与 Anthropic sandbox-runtime）
- 支持 subagents、workflows、MCP 服务器与 AGENTS.md 信任规则
- print 模式（kopi -p）支持管道输入单次执行

## 适用场景

- 在终端中让 Agent 规划并执行代码修改，逐步审批
- 通过管道将 git diff 交给 Agent 做代码审查
- 需要沙箱隔离与权限规则控制的自动化编码任务

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L9: Kopi is a terminal coding agent in Go, one binary, built on PiG, with subagents, workflows, permission rules and an 
> L10: It starts in plan mode and asks before acting outside the sandbox.

## 星数曲线

```mermaid
xychart-beta
    title "keyute/kopi 星数(近 8 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-31"]
    y-axis "stars" 5 --> 14
    line [6, 8, 9, 10, 11, 12, 13, 13]
```

2026-12-02 6 → 2026-12-31 13（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `85ad1ae9c4cf` · [字段定义](../../DATASET.md)*
