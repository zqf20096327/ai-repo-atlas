# bigduu/Bamboo-agent

⭐ 28 · Rust · MIT · 推送 2026-12-20 · [GitHub](https://github.com/bigduu/Bamboo-agent) · [官网](https://bigduu.github.io/Pavilion/) · 个人维护 · 中文 README

**本地优先的 Rust agent 运行时：会话、工具、MCP 与多代理调度**

以 Rust 实现的 agent harness 与运行时，提供会话管理、工具与 MCP 接入、子代理（sub-agents）、工作流、定时任务与上下文组装，可通过 CLI、HTTP/SSE/WebSocket 或 Rust/多语言 SDK 使用。Supervisor 组件可在多个会话间分配任务、跟踪进度并处理审批。会话数据保留在本机；首次使用需选择 provider 并填入 API key。附带 Bodhi 桌面应用负责准备和运行 Bamboo，本地内存功能默认关闭。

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

- CLI、HTTP/SSE/WebSocket 与 Rust 及 Python/JS/TS/Go/Java SDK 多种接入方式
- Supervisor 跨会话分配任务、跟踪进度与收集结果
- 接入项目工具与 MCP，带权限检查
- 基于 Jiandu 的本地记忆存储与检索，含中英文语义匹配选项

## 适用场景

- 在终端本地运行具备工具调用的 agent 任务
- 通过 HTTP/SSE/WebSocket 将 agent 能力接入自有服务
- 用 Supervisor 同时推进多个 agent 会话并集中审批

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: Our goal is to build the most advanced open-source agent harness with a fast Rust runtime. Run it from your terminal
> L59:     Router <-->|Request and reply| Provider["LLM APIs · OpenAI-compatible (incl. local) · Anthropic · Gemini"]
> L60:     Bamboo <-->|Permission checks / tool results| Tools["Project tools and MCP"]

## 星数曲线

```mermaid
xychart-beta
    title "bigduu/Bamboo-agent 星数(近 6 点)"
    x-axis ["2026-11-22", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-13", "2026-12-21"]
    y-axis "stars" 23 --> 29
    line [24, 25, 26, 27, 28, 28]
```

2026-11-22 24 → 2026-12-21 28（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `214b9bd76a95` · [字段定义](../../DATASET.md)*
