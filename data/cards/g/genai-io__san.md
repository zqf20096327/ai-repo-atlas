# genai-io/san

⭐ 148 · Go · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/genai-io/san) · [官网](https://genai-io.github.io/san/) · 组织维护 · 中文 README

**终端 AI 编程 agent 的 Go 单二进制运行时**

用 Go 编写的终端 agent 运行时，单一原生二进制，无需 Node.js 或 Python。提供系统提示词、persona、skills、tools 等机制来塑造 agent 行为，支持子代理并行与跨会话 /group 消息，可配置执行权限并查看模型上下文与工具调用。README 给出 Homebrew、安装脚本、PowerShell、go install 及源码构建五种安装途径，支持交互、一次性、管道打印等运行模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一原生 Go 二进制，无 Node.js/Python 依赖
- 通过 system prompts、personas、skills、tools 定制 agent 行为
- 子代理并行与跨会话 /group 消息协调
- 可配置执行权限并检视模型上下文与工具调用

## 适用场景

- 在终端里与所选模型进行交互式 agent 会话
- 通过管道模式（san -p）在脚本中调用 agent
- 在本地检视并控制 agent 的工具调用与上下文
- 按 persona/skills 扩展自定义 agent 行为

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L24: - **Small and fast** — A single native Go binary with minimal context overhead. No Node.js or Python required.
> L25: - **A less opinionated harness** — A model-agnostic runtime with a consistent interface for shaping agent behavior 
> L91: san                          # interactive

## 星数曲线

```mermaid
xychart-beta
    title "genai-io/san 星数(近 11 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-16", "2026-12-23"]
    y-axis "stars" 122 --> 150
    line [124, 129, 130, 132, 135, 139, 143, 145, 147, 148, 148]
```

2026-11-24 124 → 2026-12-23 148（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `64a7f74350fa` · [字段定义](../../DATASET.md)*
