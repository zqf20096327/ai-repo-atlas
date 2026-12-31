# cocoyes/zhizhi-agent-runtime

⭐ 181 · Go · MIT · 推送 2026-12-30 · [GitHub](https://github.com/cocoyes/zhizhi-agent-runtime) · [官网](https://deepyou.top) · 个人维护 · 中文 README

**Go 语言的 AI Agent 运行时库：接入模型与工具构建多步任务**

Zhizhi（知枝）是一个用于构建 AI Agent 的 Go 运行时库：接入任意模型端点后，将业务 Go 函数注册为工具，由运行时管理工具调用、执行预算、审批检查点与执行证据。支持流式响应、ReAct 工具循环、带依赖图与并行执行的 Plan-and-Execute 模式、失败后重规划、MCP 服务器连接、SKILL.md 格式的本地 Skills 按需加载，以及经审批后在一次性 Docker 容器中运行 Python 脚本。另提供 JSONL/OpenTelemetry 观测与独立的实时语音 API。需 Go 1.25+ 与支持工具调用的模型端点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 工具为普通类型化 Go 函数，schema 自动反射并做运行时校验
- 复杂模式构建依赖图，独立步骤并行执行，预算内可重规划
- MCP 懒连接与 allowlist 控制，多服务器能力选择机制
- Skills 按需检索加载，经审批后在一次性 Docker 容器执行脚本

## 适用场景

- 在 Go 服务中为业务函数构建可对话的 Agent 入口
- 编排带依赖与失败恢复的多步任务自动化流程
- 接入 MCP 服务器扩展远程工具能力
- 在可审计的沙箱容器中运行经过审批的 Skill 脚本

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L11: Zhizhi (知枝) is a Go runtime for building AI Agents. Connect a model, register your business functions as tools, and
> L13: Use it inside a Go service, assistant, or automation application. You supply the model and business integrations; Z

## 星数曲线

```mermaid
xychart-beta
    title "cocoyes/zhizhi-agent-runtime 星数(近 8 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-14", "2026-12-26", "2026-12-31"]
    y-axis "stars" 179 --> 187
    line [186, 185, 184, 183, 181, 180, 181, 181]
```

2026-12-02 186 → 2026-12-31 181（-5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `0eb1640a2b7d` · [字段定义](../../DATASET.md)*
