# zendev-sh/zenflow

⭐ 61 · Go · Apache-2.0 · 推送 2026-11-02 · [GitHub](https://github.com/zendev-sh/zenflow) · [官网](https://zenflow.sh) · 个人维护

**用 YAML 声明式编排多智能体工作流的 Go 引擎**

zenflow 是一个 Go 编写的多智能体编排与工作流引擎：工作流以声明式 YAML 描述（步骤、依赖、并行、CEL 条件、循环、子工作流复用），由 LLM 协调器经 hub-and-spoke 邮箱路由事件，投递机制声明为 race-safe；智能体可调用 MCP 工具。提供 flow/goal/agent 三种 CLI 模式与 Go 库嵌入形态，打包为单个静态二进制。需调用外部 LLM 提供商。v1.0 前 API 与 YAML schema 可能变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 声明式 YAML 工作流：DAG 步骤、并行、CEL 条件、循环与子工作流 includes
- LLM 协调器 + 每代理邮箱的 race-safe 消息投递
- 原生 MCP 工具接入（stdio/HTTP/SSE），无需 Go 代码或重编译
- 单静态 Go 二进制，可作 CLI 或 Go 库嵌入

## 适用场景

- 把固定的多智能体流程写成 YAML DAG 并在 CI 中确定性执行
- 让协调器根据输入动态规划并运行工作流
- 给已有 Go 服务嵌入多智能体执行能力
- 通过 MCP 配置文件给智能体接入现成工具服务器

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L7:  A production multi-agent harness. Declarative YAML agent workflows; an LLM coordinator routes events through hub-an
> L34: - **Declarative YAML agent workflows.** Multi-agent workflows expressed in a small composable spec: steps, dependen
> L41: - **Embed anywhere.** CLI for one-shot runs (`zenflow flow`, `zenflow goal`, `zenflow agent`); Go library primitive

## 星数曲线

```mermaid
xychart-beta
    title "zendev-sh/zenflow 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-12-18", "2026-12-23", "2026-12-24"]
    y-axis "stars" 58 --> 62
    line [59, 60, 61, 61]
```

2026-11-25 59 → 2026-12-24 61（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `74ae40a8e339` · [字段定义](../../DATASET.md)*
