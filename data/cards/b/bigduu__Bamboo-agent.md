# bigduu/Bamboo-agent

⭐ 28 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/bigduu/Bamboo-agent) · [官网](https://bigduu.github.io/Pavilion/) · 个人维护 · 中文 README

**面向开发者并集成到应用的本地优先 Rust agent 运行时**

Bamboo 是一个以 Rust 编写的本地 agent 运行时与 CLI 工具：启动会话后将模型接入本地文件、命令与 MCP 工具，会话数据保存在本机，执行过程以流式事件输出。提供 Supervisor 多子代理调度、HTTP 服务端（bamboo serve）、Rust SDK 与 Python/JS/TS/Go/Java 客户端 SDK；首次使用通过设置向导配置 provider 与 API key。macOS/Linux/Windows 提供预编译可执行文件，Rust 用户可用 Cargo 安装；配套 Bodhi 桌面端为可选载体，本地语义记忆（Jiandu/MiniLM）默认关闭。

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

- 会话、工具、技能、MCP、子代理、工作流与上下文组装的运行时能力集
- HTTP/SSE/WebSocket 服务化：bamboo serve + 多语言 SDK 嵌入
- Supervisor 跨会话分派子代理，提交需人工审核
- 本地会话存储与可选本地语义记忆（MiniLM 编码器）

## 适用场景

- 在终端直接运行 agent 读取项目 README 并返回测试命令
- 把 agent 运行时嵌入自己的 Rust 或其他语言应用
- 通过 HTTP 服务把 agent 提供给客户端并流式订阅变更
- 用 Supervisor 把跨多会话的目标拆分给子代理执行

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Run an AI agent from your terminal or embed it in your application.** Bamboo is a Rust runtime that connects your 
> L63: |Use case|Entry point|
> L68: |Write a client in another language|See the Python, JavaScript, TypeScript, Go, and Java SDKs.|

## 星数曲线

```mermaid
xychart-beta
    title "bigduu/Bamboo-agent 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-11-30", "2026-12-02", "2026-12-13", "2026-12-26"]
    y-axis "stars" 24 --> 29
    line [25, 26, 27, 28, 28]
```

2026-11-27 25 → 2026-12-26 28（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `0404cfdb69a0` · [字段定义](../../DATASET.md)*
