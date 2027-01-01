# tawfiknasser/AISpace

⭐ 20 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/tawfiknasser/AISpace) · 个人维护

**把 AI CLI 会话组织为图结构的多智能体协作框架**

以图为组织形式的 agentic AI 工作框架：每个 AI 会话是图上的节点，用户可在图上创建会话、建立上下文链接、分组容器、设定边界，并通过 Agent API 让会话互相通信、fork、启动 worker、写入文档与群聊。运行依赖 Node.js 20+ 且 PATH 中需至少一个 AI CLI（GitHub Copilot CLI 或 Claude Code），不包装或替换这些 CLI，而是运行真实会话并注入指令、作用域令牌与上下文。提供 Web UI（2D/3D 图）、CLI 全局安装与 GitHub Copilot 插件。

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

- 会话即节点：链接、容器、边界控制上下文共享
- Agent API 与 skills 让会话自主改图、互发消息、组队协作
- 自动化：Agent flows、定时 agent、队列、触发器（webhook/文件/GitHub PR）
- 2D/3D 图视图与时间线回放

## 适用场景

- 把大任务拆给多个 AI 会话并各自控制可见上下文
- 用多评审投票等 Agent Flow 模式跑代码审查
- 在本地与远程机器/Codespaces 上运行 agent worker

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L107: AI Space doesn't wrap or replace your AI CLI. It runs real sessions, reads their
> L79: |**AI CLI**|At least one on your `PATH`, picked per session: • GitHub Copilot CLI (`copilot`): supports everything 

## 星数曲线

```mermaid
xychart-beta
    title "tawfiknasser/AISpace 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-12-30 20 → 2027-01-01 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `950f2b273a29` · [字段定义](../../DATASET.md)*
