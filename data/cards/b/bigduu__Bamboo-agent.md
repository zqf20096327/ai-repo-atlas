# bigduu/Bamboo-agent

⭐ 28 · Rust · MIT · 推送 2026-12-26 · [GitHub](https://github.com/bigduu/Bamboo-agent) · [官网](https://bigduu.github.io/Pavilion/) · 个人维护 · 中文 README

**本地优先的 Rust agent 运行时：管理会话、工具与多 agent 协作**

以 Rust 编写的 agent 运行时与 CLI：为 agent 会话提供文件、命令与 MCP 工具访问，本地保存会话记录，通过终端或应用流式输出进度。提供 Supervisor 多会话协调与子 agent 派发、HTTP 服务（bamboo serve）、Rust/Python/JS/TS/Go/Java SDK、工作流与定时任务、本地记忆检索（Jiandu）、桌面应用 Bodhi。README 附 CLI 启动、任务派发、桌面启动与记忆检索的基准数据，并注明部分实验不构成端到端准确率结论。面向需要构建或运行 agent 的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 会话、工具、技能、MCP、子 agent、工作流与调度的本地运行时
- Supervisor 多会话协调，子 agent 提交需人工审查
- bamboo serve 提供 HTTP/SSE/WebSocket 传输，附多语言 SDK
- Jiandu 本地记忆检索与 MiniLM 语义匹配（默认关闭）

## 适用场景

- 在终端给 agent 派发读文件、跑测试等编码任务
- 用 Supervisor 拆分目标给多个会话并审查结果
- 通过 HTTP 服务或 SDK 把 agent 嵌入自己的应用

## 场景标签

`Agent 框架` `多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Run a task in your terminal or coordinate several sessions with Supervisor.** Bamboo is a Rust agent runtime. Choo
> L63: ## Build with Bamboo
> L71: |Write a client in another language|See the Python, JavaScript, TypeScript, Go, and Java SDKs.|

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `c269b5cc8811` · [字段定义](../../DATASET.md)*
