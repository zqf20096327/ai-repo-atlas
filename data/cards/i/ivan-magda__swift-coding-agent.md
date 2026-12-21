# ivan-magda/swift-coding-agent

⭐ 188 · Swift · MIT · 推送 2026-12-20 · [GitHub](https://github.com/ivan-magda/swift-coding-agent) · [官网](https://swift-coding-agent.ivanmagda.dev) · 个人维护

**Swift 逐阶段重写的 Claude Code 风格编码 Agent CLI，用于学习架构**

以 Swift 6.2 从零实现一个 Claude Code 风格的终端编码 Agent，按 9 个阶段递进构建：核心循环 + bash 工具、文件读写与路径安全、Todo 追踪、子 Agent、技能加载、三层上下文压缩、基于依赖 DAG 的任务系统、后台任务。架构为双 target 的 SPM 工程（Core 库 + CLI 可执行文件 `agent`），直接以 AsyncHTTPClient 调用 Anthropic Messages API，运行于 macOS/Linux。定位是编码 Agent 架构的阶段性探索，明确声明不是 Claude Code 的完整克隆或生产级工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 固定的 Agent 循环 + 可扩展工具处理器字典的极简架构
- 9 个阶段覆盖工具分发、子 Agent、技能加载与上下文压缩
- 直接对 Anthropic Messages API 发 HTTP 请求（含 SSE 流式）
- 配套 9 篇系列文章说明每阶段机制

## 适用场景

- 想逐阶段理解编码 Agent 内部机制的开发者学习
- 参考其 Swift 实现构建自己的命令行编码助手
- 研究小工具集 + 紧凑循环这类 Agent 设计取舍

## 场景标签

`编码 Agent` `教程课程` · 领域:编码与开发

## 证据(README 行号)

> L3: Exploring the architecture of coding agents by rebuilding a Claude Code-style CLI from scratch in Swift.
> L81: **CLI** is the entry point. The executable is named `agent`.
> L83: The agent talks to `POST https://api.anthropic.com/v1/messages` over raw HTTP, built on AsyncHTTPClient. It runs on

## 星数曲线

```mermaid
xychart-beta
    title "ivan-magda/swift-coding-agent 星数(近 7 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-12-04", "2026-12-06", "2026-12-20", "2026-12-21"]
    y-axis "stars" 184 --> 189
    line [185, 186, 185, 186, 187, 188, 188]
```

2026-11-22 185 → 2026-12-21 188（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `911da836d33f` · [字段定义](../../DATASET.md)*
