# haschka/nuclear-agent

⭐ 4 · C · MIT · 推送 2026-12-20 · [GitHub](https://github.com/haschka/nuclear-agent) · 个人维护

**为自托管模型服务的 C 语言终端编码 agent，多端点协同**

用 C 编写的终端编码 agent，面向用户自己运行的模型：通过 OpenAI 兼容接口接入 llama.cpp、vLLM、SGLang 等本地端点，提供文件编辑、shell、grep/glob、web 搜索、LSP 诊断与 MCP 服务器等工具。核心机制是四种运行模式：single、ensemble（多 worker 互相交叉检验并由 judge 投票）、orchestra（主模型规划并并行委派子 agent）、team。每次修改默认先展示 diff 征求确认，shell 命令在沙箱中运行，模型仅能访问项目目录与 /tmp。需 C11 编译器与 ncursesw、json-c、libcurl 从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四种模式：single / ensemble（judge 投票）/ orchestra（并行子agent）/ team
- 面向本地模型：恢复 Qwen 文本中的工具调用、字节稳定前缀以命中 prompt 缓存、无空闲超时
- 完整工具集：diff 编辑、shell、grep/glob、web 搜索、语言服务器、MCP（stdio/HTTP/SSE）
- 权限控制：每步确认、会话级允许规则、目录信任、沙箱限制在项目与 /tmp

## 适用场景

- 在多台自托管推理服务器上协同完成编码任务
- 让多个本地模型互相检验方案并由 judge 选优
- 对修改权限要求严格、需要逐步确认与沙箱的终端 agent 工作流

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L6: **A coding agent for the terminal, written in C, for the models you run
> L7: yourself.** nuclear-agent talks to any OpenAI-compatible endpoint (llama.cpp,
> L9: can put several of your servers to work on one task: as an **ensemble** of
> L11: judged, or as an **orchestra** in which a lead model plans, delegates to

## 星数曲线

```mermaid
xychart-beta
    title "haschka/nuclear-agent 星数(近 3 点)"
    x-axis ["2026-12-26", "2026-12-28", "2026-12-30"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-26 3 → 2026-12-30 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `a5e2d6603871` · [字段定义](../../DATASET.md)*
