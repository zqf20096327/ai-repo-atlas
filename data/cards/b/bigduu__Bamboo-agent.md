# bigduu/Bamboo-agent

⭐ 28 · Rust · MIT · 推送 2026-12-21 · [GitHub](https://github.com/bigduu/Bamboo-agent) · [官网](https://bigduu.github.io/Pavilion/) · 个人维护 · 中文 README

**本地优先的 Rust agent 运行时：会话、工具、MCP 与子代理编排**

用 Rust 编写的本地优先 agent 框架与运行时，提供会话管理、工具调用、技能、MCP、子代理、工作流、定时任务与上下文组装，可通过 CLI、HTTP/SSE/WebSocket 服务或 Rust/Python/JS/TS/Go/Java SDK 接入。Supervisor 可将目标拆解为多个隔离会话并跟踪结果与审批。模型通过设置向导选择并填入 API key，支持 OpenAI 兼容（含本地）端点、Anthropic 与 Gemini。提供预编译可执行文件、Cargo 安装及 Bodhi 桌面应用；本地记忆依赖可选的 Jiandu/Nova 插件（npm 自动安装，默认禁用）。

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

- CLI、HTTP/SSE/WebSocket 服务与多语言 SDK 多种接入方式
- Supervisor 多会话编排与隔离 worktree 的子代理执行
- 本地优先：会话保留在本机，本地记忆服务默认禁用
- 支持 MCP 工具与 OpenAI 兼容（含本地）模型端点

## 适用场景

- 在终端或浏览器里给 agent 派发编码与文件处理任务
- 用 Supervisor 同时跟踪多个会话并审批结果
- 通过 HTTP/SDK 将 agent 能力嵌入自有应用

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: Our goal is to build the most advanced open-source agent harness with a fast Rust runtime. Run it from your terminal
> L57:     Client["CLI · HTTP · Rust SDK"] <-->|Prompt / reply and events| Bamboo["Bamboo agent loop · local sessions"]
> L59:     Router <-->|Request and reply| Provider["LLM APIs · OpenAI-compatible (incl. local) · Anthropic · Gemini"]

## 星数曲线

```mermaid
xychart-beta
    title "bigduu/Bamboo-agent 星数(近 6 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-13", "2026-12-22"]
    y-axis "stars" 23 --> 29
    line [24, 25, 26, 27, 28, 28]
```

2026-11-23 24 → 2026-12-22 28（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `d4a4d6e16177` · [字段定义](../../DATASET.md)*
