# genai-io/san

⭐ 148 · Go · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/genai-io/san) · [官网](https://genai-io.github.io/san/) · 组织维护 · 中文 README

**Go 编写的模型无关终端 AI 编码 Agent 运行时**

以单个原生 Go 二进制分发的终端 Agent 工具，无需 Node.js/Python。定位为模型无关的 Agent 运行时（harness），通过系统提示词、persona、skills 和工具塑造 Agent 行为；支持子 Agent、跨会话消息、Flow 协作蓝图，可配置执行权限并检查模型上下文与工具调用。会话可继续与恢复，另有免 TUI 的管道友好的 print 模式。通过 brew、安装脚本或 go install 安装，Apache 2.0 许可。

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

- 单个原生 Go 二进制，最小上下文开销，无需 Node.js 或 Python
- 模型无关运行时，经系统提示词/persona/skills/工具塑造 Agent 行为
- 多 Agent 协调：子 Agent、跨会话消息、Flow 蓝图
- 可配置执行权限并检查模型上下文与工具调用

## 适用场景

- 在终端运行模型驱动的编码助手会话
- 通过子 Agent 与会话组协调多 Agent 任务
- 以 print 模式将 Agent 输出接入管道脚本
- 配置执行权限并检查模型上下文与工具调用

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L25: - **A less opinionated harness** — A model-agnostic runtime with a consistent interface for shaping agent behavior 
> L27: - **Control and visibility** — Configure execution permissions and inspect model context and tool calls.
> L88: Run `san`, then choose a model and add its API key when prompted.

## 星数曲线

```mermaid
xychart-beta
    title "genai-io/san 星数(近 14 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-16", "2026-12-19"]
    y-axis "stars" 118 --> 150
    line [146, 141, 120, 124, 129, 130, 132, 135, 139, 143, 145, 147, 148, 148]
```

2026-11-20 146 → 2026-12-19 148（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `9a056a8593ab` · [字段定义](../../DATASET.md)*
