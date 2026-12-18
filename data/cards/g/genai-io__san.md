# genai-io/san

⭐ 148 · Go · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/genai-io/san) · [官网](https://genai-io.github.io/san/) · 组织维护 · 中文 README

**终端 AI agent 运行时：单 Go 二进制、低上下文开销、多供应商**

以单一原生 Go 二进制分发的终端 agent 运行时，无需 Node.js 或 Python。提供模型无关的 harness 接口，通过系统提示词、persona、技能与工具塑造 agent 行为；支持子 agent、跨会话消息与 Flow 协作蓝图，并可配置执行权限、查看模型上下文与工具调用。运行 `san` 后选择模型并填入 API key 即可使用，支持交互、一次性执行、print 模式与会话恢复。维护者自称的基准数据与 Claude Code 对比见 README。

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

- 单一原生 Go 二进制，无需 Node.js/Python 运行时
- 模型无关 runtime：系统提示词、persona、skills、tools 统一接口
- 多 agent 协作：subagents、跨会话消息、Flow 蓝图
- 执行权限配置与模型上下文/工具调用检查

## 适用场景

- 在终端运行编程/任务 agent，替代重量级客户端
- 通过统一接口在不同模型供应商间切换
- 编排多个子 agent 与跨会话协作流程
- 对 agent 的权限与上下文做精细化管控

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L24: - **Small and fast** — A single native Go binary with minimal context overhead. No Node.js or Python required.
> L25: - **A less opinionated harness** — A model-agnostic runtime with a consistent interface for shaping agent behavior 
> L26: - **Multi-agent coordination** — Subagents, cross-session messaging, and Flow collaboration blueprints.

## 星数曲线

```mermaid
xychart-beta
    title "genai-io/san 星数(近 15 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-16", "2026-12-18"]
    y-axis "stars" 118 --> 150
    line [147, 146, 141, 120, 124, 129, 130, 132, 135, 139, 143, 145, 147, 148, 148]
```

2026-11-19 147 → 2026-12-18 148（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `f707a91a2816` · [字段定义](../../DATASET.md)*
