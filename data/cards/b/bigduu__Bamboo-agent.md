# bigduu/Bamboo-agent

⭐ 28 · Rust · MIT · 推送 2026-12-27 · [GitHub](https://github.com/bigduu/Bamboo-agent) · [官网](https://bigduu.github.io/Pavilion/) · 个人维护 · 中文 README

**Rust 本地优先 agent 运行时：为开发者管理会话、工具与任务**

以 Rust 实现的 AI agent harness 与运行时，提供会话恢复、工具调用、MCP 扩展、子代理协作、工作流、定时任务与上下文组装，支持 HTTP/SSE/WebSocket 传输。面向开发者与个人用户：Supervisor 会话可跨会话分派并复核项目工作，Personal Bot 管理日程与提醒。安装途径含 GitHub 预编译可执行文件、npm 与 cargo；首次使用需在向导中选择模型提供方并填入 API key。附带 Bodhi 桌面应用安装器与 CLI 启动基准数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 会话恢复与历史检索，长对话可回取早前轮次
- Agent Team/Supervisor 机制：单会话拆分检查、跨会话复核与审批
- 支持 MCP 服务器、Skills 打包、hooks 与浏览器/Nova 桌面工具
- 提供 bamboo serve 的 HTTP/SSE 接口与 Rust SDK 及多语言客户端

## 适用场景

- 让一个会话构建项目、另一个会话核对安装步骤，再由人工决定发布
- 通过 bamboo tui 或 CLI 在终端内运行带工具权限的 agent 任务
- 用 bamboo serve 构建浏览器聊天或接入 ACP 编辑器/评测框架
- 用 Ledger 与 schedule 管理个人提醒与项目决策记录

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: **A high-performance AI agent harness in Rust.** Use Personal Bot for everyday tasks and coordinate project work acr
> L117: To run workers elsewhere, configure remote workers or choose an external executor such as Claude Code or Codex.
> L141: |Start a chat over HTTP and stream events|Run `bamboo serve`. See the curl example and API and SSE reference. Buil

## 星数曲线

```mermaid
xychart-beta
    title "bigduu/Bamboo-agent 星数(近 5 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-13", "2026-12-28"]
    y-axis "stars" 24 --> 29
    line [25, 26, 27, 28, 28]
```

2026-11-29 25 → 2026-12-28 28（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `123f22a3605d` · [字段定义](../../DATASET.md)*
