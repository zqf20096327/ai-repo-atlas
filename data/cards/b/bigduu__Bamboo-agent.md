# bigduu/Bamboo-agent

⭐ 28 · Rust · MIT · 推送 2026-12-23 · [GitHub](https://github.com/bigduu/Bamboo-agent) · [官网](https://bigduu.github.io/Pavilion/) · 个人维护 · 中文 README

**本地优先的 Rust agent 运行时：让模型在终端或应用中操作文件与工具**

Bamboo 是用 Rust 编写的本地优先 agent 运行时：启动会话后由模型读取文件、执行命令、调用 MCP 工具，会话数据保存在本机并流式输出进度。核心机制包括多会话 Supervisor 调度子 agent、HTTP/SSE/WebSocket 服务接口、Rust 与多语言 SDK、本地记忆检索（Jiandu，可选 MiniLM 语义匹配）以及桌面应用 Bodhi。安装以各平台预编译可执行文件为主，也提供 Cargo 安装；README 含 Terminal-Bench 子集等基准结果。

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

- 本地会话与 MCP 工具运行时，支持 HTTP/SSE/WebSocket 服务化
- Supervisor 跨会话派发子 agent，任务提交仍需人工审阅
- 多语言 SDK（Python/JS/TS/Go/Java）与 Rust SDK 嵌入
- 本地记忆检索 Jiandu，附 LongMemEval/LoCoMo 检索基准

## 适用场景

- 在终端让 agent 读取项目并返回测试命令
- 通过 bamboo serve 把 agent 以 HTTP 接口提供给应用
- 跨多个会话拆解目标并用 Supervisor 审阅各会话证据
- 本地存储与检索历史会话中的项目决策记忆

## 场景标签

`Agent 框架` `编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Run an AI agent from your terminal or embed it in your application.** Bamboo is a Rust runtime that connects your 
> L65: |Serve an agent over HTTP|Start `bamboo serve`. Follow the curl example or API reference.|
> L67: |Embed the runtime in a Rust process|Start with the Rust SDK example.|

## 星数曲线

```mermaid
xychart-beta
    title "bigduu/Bamboo-agent 星数(近 6 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-13", "2026-12-24"]
    y-axis "stars" 23 --> 29
    line [24, 25, 26, 27, 28, 28]
```

2026-11-25 24 → 2026-12-24 28（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `bd73d3537359` · [字段定义](../../DATASET.md)*
