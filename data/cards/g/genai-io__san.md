# genai-io/san

⭐ 147 · Go · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/genai-io/san) · [官网](https://genai-io.github.io/san/) · 组织维护 · 中文 README

**单 Go 二进制的终端 agent 运行时，多模型接入**

用 Go 编写的终端 agent 运行时，以单个原生二进制分发，无需 Node.js 或 Python。提供系统提示、personas、skills、tools 等接口配置 agent 行为，支持 subagents、跨会话消息与 Flow 协作蓝图，可配置执行权限并查看模型上下文与工具调用。运行 san 后选择模型并添加 API key 即可使用，支持交互、one-shot、print 管道模式与会话恢复，自带自动更新机制。README 附与 Claude Code 的资源占用对比基准。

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

- 单个原生 Go 二进制，无 Node.js/Python 依赖
- model-agnostic 运行时，通过 system prompts/personas/skills/tools 塑造 agent 行为
- subagents、跨会话消息与 Flow 协作蓝图的多 agent 协调
- 交互/one-shot/print 三种运行模式，支持会话恢复与自动更新

## 适用场景

- 在终端里接入不同模型运行 coding agent
- 通过权限配置与上下文检查控制 agent 执行行为
- 用 subagents 与跨会话消息组织多 agent 协作

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L23: - **Small and fast** — A single native Go binary with minimal context overhead. No Node.js or Python required.
> L24: - **A less opinionated harness** — A model-agnostic runtime with a consistent interface for shaping agent behavior 
> L87: Run `san`, then choose a model and add its API key when prompted.

## 星数曲线

```mermaid
xychart-beta
    title "genai-io/san 星数(近 18 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 58 --> 157
    line [66, 147, 148, 149, 147, 146, 141, 120, 124, 129, 130, 132, 135, 139, 143, 145, 147, 147]
```

2026-11-07 66 → 2026-12-07 147（+81）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `5b828019574b` · [字段定义](../../DATASET.md)*
