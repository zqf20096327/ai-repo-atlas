# andycungkrinx91/konoha

⭐ 203 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/andycungkrinx91/konoha) · [官网](https://github.com/andycungkrinx91/konoha#readme) · 个人维护 · 中文 README

**为 8 款 AI 编程客户端提供本地 MCP 工具编排与上下文节省**

本地运行的 MCP 编排平台，与用户现有 AI 编程客户端（Cursor、Claude Code、Codex、Antigravity 等 8 款）协作而非替代：通过 LangGraph 状态机调度 9 个专项 agent，提供 60 个 MCP 工具，包括有界代码索引检索（只读匹配行并给出文件与行号）、SQLite FTS5 技能索引、按任务加载专项指南、本地 Playwright 测试执行，以及拦截 .env/SSH 私钥直读的常驻 guardrail。需 Node.js >= 24.0.0，npm 全局安装，另含只读防御安全与后量子密码评估模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 60 个 MCP 工具与 9 个专项 agent，经 LangGraph 状态机调度
- 有界检索声称节省 60–90% 查询 token（仅限检索，非整会话）
- 8 款客户端配置写入与备份/恢复，常驻密钥与破坏性命令 guardrail
- 本地 SQLite FTS5 索引与加密凭据 vault

## 适用场景

- 让 AI 编程助手在大项目中精确检索代码而非整文件读取
- 避免在每次新会话重复粘贴项目规范规则
- 为安全审查与后量子密码就绪检查提供只读评估

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L38: **Does Konoha replace my AI assistant?** No. Konoha is not an AI model and not a chat app. You keep using your exis
> L60: Konoha runs on **Linux**, **macOS**, and **Windows**. It works alongside **8 AI coding clients**:

## 星数曲线

```mermaid
xychart-beta
    title "andycungkrinx91/konoha 星数(近 5 点)"
    x-axis ["2026-12-19", "2026-12-21", "2026-12-26", "2026-12-27", "2026-12-29"]
    y-axis "stars" 178 --> 205
    line [180, 181, 201, 203, 203]
```

2026-12-19 180 → 2026-12-29 203（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `7f49f77adffc` · [字段定义](../../DATASET.md)*
