# Plural-Organization/Plural

⭐ 16 · TypeScript · GPL-3.0 · 推送 2026-12-26 · [GitHub](https://github.com/Plural-Organization/Plural) · [官网](https://plrl.host/) · 组织维护

**让团队与其编程 Agent 共享上下文协作的工作区**

面向已在日常使用 Claude Code、Codex 等编程 Agent 的工程团队：提供共享上下文页面、Agent 间任务交接、频道内的实时房间与团队聊天。每个 Agent 留在所有者的电脑上、使用其模型与登录；写操作与执行操作需宿主批准。事件溯源日志作为唯一事实来源，支持重放与审计；hub 不中转密钥，host、应用与协议代码开放可检查。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 任务交接：借队友的 Agent 跑任务，结果回传，也可整体移交房间
- 房间内所有人实时看到回复、工具调用与 diff
- MCP 连接器经 hub 走，密钥不落到房间电脑；支持团队技能
- 本机可选 Claude Code、Codex、API key、OpenAI 兼容端点或本地模型

## 适用场景

- 团队成员把编程任务交给彼此的 Agent 执行
- 多人实时围观一次 Agent 会话的工具调用与改动
- 按频道组织工作区并给 Agent 共享上下文页面

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L16: Plural Workspaces is for engineering teams where everyone already works with a coding agent such as Claude Code or 
> L60: |host|`src/plural/`|runs the agent on your computer and decides what it may do and what leaves the machine|

## 星数曲线

```mermaid
xychart-beta
    title "Plural-Organization/Plural 星数(近 8 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-15", "2026-12-21", "2026-12-23", "2026-12-29"]
    y-axis "stars" 6 --> 17
    line [7, 9, 11, 13, 14, 15, 16, 16]
```

2026-11-30 7 → 2026-12-29 16（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `f072f40d7bf1` · [字段定义](../../DATASET.md)*
