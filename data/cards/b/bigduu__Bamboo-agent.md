# bigduu/Bamboo-agent

⭐ 29 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/bigduu/Bamboo-agent) · [官网](https://bigduu.github.io/Pavilion/) · 个人维护 · 中文 README

**本地优先的 Rust agent 运行时，管理会话/工具/子代理/工作流**

以 Rust 编写的本地优先 agent harness 与运行时：通过 Supervisor 会话协调多个执行会话，支持会话恢复、Ledger 待办与提醒、Jiandu 项目决策记忆、定时任务与工作流、MCP 服务器接入、Skills 与 hooks 扩展、浏览器与 Nova 桌面工具，权限模式控制无人值守执行。提供 CLI、TUI、HTTP/SSE/WebSocket 服务端、ACP stdio 接口与 Rust SDK 嵌入方式。需在安装向导中选择模型提供方并配置 API key。提供 macOS/Linux/Windows 预编译可执行文件，也可经 npm 或 Cargo 安装。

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

- Supervisor 跨会话协调、Agent Team 会话内拆分检查与子代理委派
- 支持 MCP 服务器、Skills、hooks 及浏览器/Nova 桌面工具扩展
- 会话恢复、上下文检索与自适应保留的历史管理机制
- HTTP/SSE/WebSocket 服务端、ACP stdio 与 Rust SDK 多种接入入口

## 适用场景

- 在本地终端通过 CLI/TUI 运行编码与项目类 agent 任务
- 将多个执行会话按工单依赖组织并逐个审查产出
- 通过 HTTP/SSE API 把 agent 会话嵌入自建前端或编辑器
- 用定时任务与工作流自动化重复性 agent 步骤

## 场景标签

`Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L3: **A high-performance AI agent harness in Rust.** Use Personal Bot for everyday tasks and coordinate project work acr
> L141: - **Resume and steer.** Continue a saved session with `bamboo -s SESSION_ID -p "Check the failing test again."`. D
> L162: |Start a chat over HTTP and stream events|Run `bamboo serve`. See the curl example and API and SSE reference. Buil

## 星数曲线

```mermaid
xychart-beta
    title "bigduu/Bamboo-agent 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-13", "2026-12-30", "2027-01-02"]
    y-axis "stars" 26 --> 30
    line [27, 28, 29, 29]
```

2026-12-04 27 → 2027-01-02 29（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `602a2b8b8c89` · [字段定义](../../DATASET.md)*
