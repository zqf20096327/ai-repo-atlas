# EvolvingLMMs-Lab/the-harness

⭐ 221 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/EvolvingLMMs-Lab/the-harness) · [官网](https://ghostbot.lmms-lab.com) · 组织维护 · 中文 README

**驻留本地的自主 agent 框架：事件驱动+记忆+自建技能**

LMMs-Lab 开发的常驻自主 agent 运行框架（Ghost Bot），基于四层架构：语言模型按需推理、本地规则与自测技能零 token 执行、Git 支撑的行为树响应事件、worker 强制安全层。记忆与技能以本地 Markdown 和 Git 文件持久化，可随时切换模型。核心依赖为 Python 3.11 标准库，15 个官方包按需安装，提供桌面应用与 CLI，支持 MCP server、ACP agent 接入 Zed 等编辑器。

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

- 事件驱动的本地反应层：已知事件 0 token 触发本地规则与技能
- 持久记忆与自建技能以本地 Markdown/Git 文件存储
- 4 项边界守卫：权限、显式审批、日预算上限、桌面即时让渡
- 可作 MCP server 或 ACP agent，15 个官方包首次使用自动安装

## 适用场景

- 让 agent 驻留本地自动处理仓库、桌面与消息事件
- 复用 Claude Code/Codex 已登录账号驱动 agent 而无需 API key
- 以 MCP/ACP 方式把 agent 接入编辑器与其他应用
- 维护跨会话的个人记忆与日历自动化

## 场景标签

`Agent 框架` `Agent 记忆` `浏览器自动化` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L16:  Ghost Bot on The Harness : persistent memory, self-built skills, and local automation with Claude Code , Codex , o
> L64: Ghost Bot runs on The Harness's four-layer architecture. A shared `tick` coordinates the four layers without callin
> L97: the-harness mcp             # run The Harness as an MCP server

## 星数曲线

```mermaid
xychart-beta
    title "EvolvingLMMs-Lab/the-harness 星数(近 5 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16"]
    y-axis "stars" 191 --> 223
    line [193, 209, 210, 216, 221]
```

2026-12-10 193 → 2026-12-16 221（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `892fce00da9b` · [字段定义](../../DATASET.md)*
