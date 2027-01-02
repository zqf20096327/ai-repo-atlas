# ygyang11/Arktor

⭐ 168 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/ygyang11/Arktor) · [官网](https://ygyang11.github.io/Arktor/) · 个人维护 · 中文 README

**可扩展的终端 Agent Harness，提供 CLI 与 Python SDK**

Arktor 是一个运行于终端的 Agent 工具及其底层 Harness 框架：内置文件操作、终端执行、网页搜索与文献搜索工具，支持子代理委派、长任务上下文管理与实时进度控制（审批、重定向）。三层架构将 harness 核心、内置工具与 CLI 解耦，开发者可用 Python SDK 定制自己的 agent 与 harness 设计；提供交互式与 headless（-p 脚本/JSON 事件流）两种运行模式。模型与 API key 通过配置文件 ~/.arktor/arktor.yaml 设置。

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

- CLI 交互模式与 headless 脚本模式（输出 JSON 事件流）
- Python SDK 与三层架构（agent_harness/agent_app/agent_cli）支持自定义 harness
- 内置文件操作、终端执行、网页搜索、文献搜索工具
- 子代理委派、上下文管理与动作审批机制

## 适用场景

- 在终端里执行跨领域长任务（编码审查、深度研究）
- 基于 Python SDK 开发自己的 agent 与 harness 设计
- 以脚本方式批量运行任务并消费 JSON 事件流

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L16: - **Build on the harness.** Develop your own agents and experiment with harness designs using the Python SDK.
> L63: Arktor is intentionally organized into three layers so you can modify and extend the core harness, built-in tools, 
> L67: |`agent_harness`|Agent loop, context management, tool execution, permissions, …|

## 星数曲线

```mermaid
xychart-beta
    title "ygyang11/Arktor 星数(近 4 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 140 --> 170
    line [142, 158, 168, 168]
```

2026-12-30 142 → 2027-01-02 168（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `11137e99e1b3` · [字段定义](../../DATASET.md)*
