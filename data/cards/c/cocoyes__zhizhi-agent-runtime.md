# cocoyes/zhizhi-agent-runtime

⭐ 180 · Go · MIT · 推送 2026-12-22 · [GitHub](https://github.com/cocoyes/zhizhi-agent-runtime) · [官网](https://deepyou.top) · 个人维护 · 中文 README

**给 Go 开发者的 Agent 运行时：接入模型与工具完成任务**

基于 Go 的 AI Agent 运行时框架：开发者接入 OpenAI 兼容的模型端点或实现 model.Model 接口，将类型化 Go 函数注册为工具，由运行时管理工具执行、预算限制、审批检查点与执行证据。支持 ReAct 工具循环、Plan-and-Execute 依赖图调度、条件重规划、MCP 服务器接入、本地 Skill 按需加载，以及在一次性 Docker 容器中执行审批后的 Python 脚本。通过 go get 作为库引入 Go 服务使用，工具调用需模型支持 function calling，Docker 仅在 Skill 脚本执行时需要。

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

- 类型化 Go 函数自动反射为工具 schema，参数与结果运行时校验
- 复杂模式构建依赖图，独立步骤并行执行，预算内条件重规划
- MCP 服务器懒加载连接与能力选择，本地 Skill 目录按需索引加载
- 预算控制（步数/模型调用/工具调用/超时）与审批检查点恢复

## 适用场景

- 在 Go 服务中构建对话助手与流式输出应用
- 用 Plan-and-Execute 编排多步骤业务自动化流程
- 接入 MCP 服务器并按需加载本地 Skill 扩展能力
- 在受控 Docker 容器中运行审批过的 Skill Python 脚本

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L11: Zhizhi (知枝) is a Go runtime for building AI Agents. Connect a model, register your business functions as tools, and
> L26: Requires **Go 1.25+** and a model endpoint. The built-in adapter supports OpenAI-compatible Chat Completions; you c

## 星数曲线

```mermaid
xychart-beta
    title "cocoyes/zhizhi-agent-runtime 星数(近 8 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-14", "2026-12-23"]
    y-axis "stars" 179 --> 187
    line [184, 186, 185, 184, 183, 181, 180, 180]
```

2026-11-24 184 → 2026-12-23 180（-4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `7c233befd6cd` · [字段定义](../../DATASET.md)*
