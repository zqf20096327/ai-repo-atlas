# EvolvingLMMs-Lab/the-harness

⭐ 235 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/EvolvingLMMs-Lab/the-harness) · [官网](https://ghostbot.lmms-lab.com) · 组织维护 · 中文 README

**随用户共同成长的常驻自治 agent 及其运行框架**

由 LMMs-Lab 维护的开源常驻自治 agent（Ghost Bot）与其运行框架 The Harness：以事件驱动的四层架构协调语言模型与本地反应层，重复任务编译为零 token 本地规则与自测技能，记忆以本地 Markdown/Git 文件持久化。桌面应用支持 macOS/Windows/Linux，另提供 npm/pip 安装的 CLI；通过 ACP 委托 Claude Code、Codex 等编码代理，或接入多种云端/本地 LLM。内置权限边界、审批、预算上限与桌面让位等安全层。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 事件驱动本地反应层（Git-backed Behavior Tree），已知事件零 token 处理
- 本地 Markdown/Git 持久记忆与自建技能，可随时切换模型
- 四层架构：语言模型、已学习策略、反应层、安全层
- 包化能力：浏览器、桌面控制、GitHub、飞书、QQ、Discord、MCP/ACP 等

## 适用场景

- 让常驻 agent 处理重复性仓库与桌面自动化任务
- 以 Claude Code/Codex 等现有登录运行自治代理而不需额外 API key
- 把 GitHub 通知、邮件、聊天频道统一为 agent 可响应的事件空间
- 在 Zed 等编辑器中以 ACP agent 方式接入 The Harness

## 场景标签

`Agent 记忆` `浏览器自动化` `GUI 自动化` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L15:  An autonomous agent that lives and grows with you.
> L70: Ghost Bot runs on The Harness's four-layer architecture. A shared `tick` coordinates the four layers without callin
> L103: the-harness mcp             # run The Harness as an MCP server

## 星数曲线

```mermaid
xychart-beta
    title "EvolvingLMMs-Lab/the-harness 星数(近 9 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21"]
    y-axis "stars" 189 --> 239
    line [193, 209, 210, 216, 221, 227, 232, 233, 235]
```

2026-12-10 193 → 2026-12-21 235（+42）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `dc057422d7a4` · [字段定义](../../DATASET.md)*
