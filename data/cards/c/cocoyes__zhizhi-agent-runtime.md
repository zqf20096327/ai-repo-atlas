# cocoyes/zhizhi-agent-runtime

⭐ 181 · Go · MIT · 推送 2026-12-30 · [GitHub](https://github.com/cocoyes/zhizhi-agent-runtime) · [官网](https://deepyou.top) · 个人维护 · 中文 README

**给 Go 开发者的 Agent 运行时：接模型+注册工具即可构建**

zhizhi 是一个 Go 语言 AI Agent 运行时库：接入模型端点后将业务函数注册为工具，由 Agent 调用完成任务。支持 ReAct 工具循环与 Plan-and-Execute 多步工作流，含依赖图、并行执行、条件分支与预算内重规划。提供预算限制、副作用声明、审批检查点与断点恢复、JSONL/OpenTelemetry 可观测性，可接入 MCP 服务器、按需加载本地 Skills 并在一次性 Docker 容器中执行审批后的 Python 脚本。需 Go 1.25+ 与模型端点；工具工作流要求模型支持 tool calling。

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

- 内置 OpenAI 兼容 Chat Completions 适配器，也可实现 model.Model 接口接入其他提供方
- Plan-and-Execute 多步执行：依赖图、并行步骤、失败重规划
- 预算限制（步数/模型调用/超时）、审批检查点与跨进程重启的检查点恢复
- MCP 服务器接入与本地 SKILL.md Skills 按需加载，Skill 脚本可在受限一次性容器中运行

## 适用场景

- 在 Go 服务中构建流式对话助手与多模态应用
- 编排需要依赖管理与失败恢复的多步自动化任务
- 接入 MCP 服务器扩展远程工具能力
- 在审计可控的沙箱容器中执行 Skill 脚本

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L11: Zhizhi (知枝) is a Go runtime for building AI Agents. Connect a model, register your business functions as tools, and
> L13: Use it inside a Go service, assistant, or automation application. You supply the model and business integrations; Z
> L26: Requires **Go 1.25+** and a model endpoint. The built-in adapter supports OpenAI-compatible Chat Completions; you c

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `b1acef57d361` · [字段定义](../../DATASET.md)*
