# genai-io/san

⭐ 139 · Go · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/genai-io/san) · [官网](https://genai-io.github.io/san/) · 组织维护 · 中文 README

**Go 单二进制终端 coding agent 运行时：多 agent 协作与会话管理**

以单个原生 Go 二进制发布的终端 agent harness：模型无关，通过系统提示、persona、skills 与 tools 提供一致的 agent 行为配置接口。支持子 agent 并行、跨会话 /group 消息、san desk 多会话控制台，可配置执行权限并检查模型上下文与工具调用。无需 Node.js/Python，运行 san 后选择模型并填入 API key 即可交互、one-shot、管道输出或恢复历史会话。README 提供与 Claude Code 的资源占用与 harness 上下文开销基准数据。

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

- 单原生 Go 二进制，无 Node.js/Python 依赖
- 子 agent、跨会话 /group 消息与 san desk 多会话控制
- 可配置执行权限，检查模型上下文与工具调用
- 交互、one-shot、print 管道模式与会话恢复

## 适用场景

- 在终端用 CLI agent 完成代码解释与编码任务
- 用多会话控制台并行管理多个 agent 会话
- 在资源受限环境下运行低开销的编码助手

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L24: - **Small and fast** — A single native Go binary with minimal context overhead. No Node.js or Python required.
> L25: - **A less opinionated harness** — A model-agnostic runtime with a consistent interface for shaping agent behavior 
> L26: - **Multi-agent coordination** — Subagents, cross-session `/group` messaging, and `san desk` for AI-assisted multi-

## 星数曲线

```mermaid
xychart-beta
    title "genai-io/san 星数(近 11 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-16", "2026-12-25", "2026-12-26"]
    y-axis "stars" 128 --> 149
    line [129, 130, 132, 135, 139, 143, 145, 147, 148, 139, 139]
```

2026-11-27 129 → 2026-12-26 139（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `ef3f9142a1e7` · [字段定义](../../DATASET.md)*
