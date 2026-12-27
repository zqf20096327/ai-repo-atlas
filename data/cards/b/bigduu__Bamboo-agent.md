# bigduu/Bamboo-agent

⭐ 28 · Rust · MIT · 推送 2026-12-26 · [GitHub](https://github.com/bigduu/Bamboo-agent) · [官网](https://bigduu.github.io/Pavilion/) · 个人维护 · 中文 README

**本地优先的 Rust agent 运行时：会话、工具与多 agent 协调**

Bamboo 是一个本地优先的 Rust agent 运行时与 CLI 工具：用户选择模型与权限后，agent 可操作文件、执行命令、调用 MCP 工具，会话存储在本地，进度通过终端或 HTTP/SSE/WebSocket 流式输出。提供 Supervisor 多会话调度、子 agent、工作流与定时任务；支持以 bamboo serve 提供 HTTP 服务，并有 Rust/Python/JavaScript/TypeScript/Go/Java SDK。另有 Bodhi 桌面应用封装运行，以及基于 Jiandu 的本地记忆检索与本地 MiniLM 语义匹配（默认关闭）。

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

- 会话本地存储，支持 HTTP/SSE/WebSocket 流式输出
- Supervisor 跨多会话分配目标，执行结果需人工审查后接受
- 多语言 SDK 与 bamboo serve HTTP 服务嵌入方式
- 本地记忆组件 Jiandu 支持会话检索与别名查询

## 适用场景

- 在终端给 agent 下达读取项目文件、运行测试等任务
- 用 Supervisor 协调多个会话并行完成构建检查与文档审查
- 通过 HTTP 或 SDK 将 agent 运行时嵌入自己的应用
- 本地保存并检索历史会话中的项目决策记录

## 场景标签

`Agent 框架` `编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Run a task in your terminal or coordinate several sessions with Supervisor.** Bamboo is a Rust agent runtime. Choo
> L67: |Serve an agent over HTTP|Start `bamboo serve`. Follow the curl example or API reference.|
> L69: |Embed the runtime in a Rust process|Start with the Rust SDK example.|

## 星数曲线

```mermaid
xychart-beta
    title "bigduu/Bamboo-agent 星数(近 5 点)"
    x-axis ["2026-11-28", "2026-11-30", "2026-12-02", "2026-12-13", "2026-12-27"]
    y-axis "stars" 24 --> 29
    line [25, 26, 27, 28, 28]
```

2026-11-28 25 → 2026-12-27 28（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `93f9dacbedaa` · [字段定义](../../DATASET.md)*
