# darelikz/Agent-Relay

⭐ 7 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/darelikz/Agent-Relay) · 个人维护 · 中文 README

**团队多人共享 AI Agent 会话与经审核记忆的工作台**

基于 Node.js/pnpm 的自托管 Web 工作台：团队成员各自登录同一 Topic，共享一条对话并接力提问，系统记录每条消息作者、按 FIFO 串行请求，并把有界成功历史与经审核的团队记忆注入真实 Agent CLI 执行。支持工作区成员/角色权限、Agent 配置档案、stdio MCP 工具的申请-审批流程。记忆选择为规则匹配而非语义检索；无沙箱，CLI 与 MCP 在 API 主机上执行并共享凭据，UI 为中文，处于 Experimental Alpha 阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 多成员共享同一 Topic 对话，FIFO 请求队列与作者记录
- 团队记忆需 Owner/Admin 审核，按策略注入后续请求
- stdio MCP 工具的发现、申请、审批与结果记录
- 接入 OpenCode/Codex/Claude Code/CodeBuddy 四个 CLI 运行时

## 适用场景

- 团队多人接力使用同一个真实 Agent CLI 会话
- 沉淀需要管理员审核的团队共享记忆供后续请求使用
- 对 AI 可调用的 MCP 工具做人工审批管控

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Multi-user AI collaboration with shared conversations and reviewed team memory.
> L18: Team members sign in with their own accounts, open the same Topic, see one shared conversation and continue each ot
> L58: Registration and team setup do not require model credentials. Real replies require a working CLI on the API host. M

## 星数曲线

```mermaid
xychart-beta
    title "darelikz/Agent-Relay 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-23"]
    y-axis "stars" 6 --> 8
    line [7, 7]
```

2026-12-18 7 → 2026-12-23 7（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `1ac26188d0eb` · [字段定义](../../DATASET.md)*
