# devoidfury/hotdog

⭐ 34 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/devoidfury/hotdog) · 个人维护

**面向本地开源模型的零依赖 agent 运行框架（需 Bun）**

以纯 TypeScript 源码形态提供的 agent harness，面向本地/open-weight 模型：接入 llama.cpp、llama-swap、vllm 或任意 OpenAI 兼容端点，在自有硬件上运行 agent 栈。运行时依赖为空，仅需 Bun（>=1.4.3），可从源码 git clone 运行或经 npm 安装同名包。提供 one-shot CLI、交互式 CLI、Web UI 与 stdio JSONL 四种界面，内置工具调用、扩展架构、profiles、MCP 客户端、子代理/工作流、定时任务与工具审批门控；工具默认在进程外执行器中运行，Linux/macOS 可加沙箱围栏。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零运行时依赖，整仓 TypeScript 源码即运行时，仅需 Bun
- 支持 llama.cpp/llama-swap/vllm 等本地后端与任意 chat-completions 兼容端点
- 四种界面：one-shot CLI、交互式 CLI、Web UI、stdio JSONL 机器接口
- MCP 客户端、子代理/工作流、profiles、扩展机制与 userGate 工具审批

## 适用场景

- 在自有硬件上用本地模型跑编码/文件操作 agent
- 为自建推理服务（llama.cpp/vllm）搭建带工具调用与沙箱的 agent 运行时
- 通过扩展与 profiles 定制专属 agent 并以 JSONL 接口做程序化集成

## 场景标签

`Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L3: **agent harness built for local, open-weight models.** Point it at llama.cpp, llama-swap, vllm, or any OpenAI-compat
> L65: - **Local first.** Built and tested daily against local backends (llama-swap, llama.cpp, vllm, ds4).
> L83: - **MCP client** -- Connect to Model Context Protocol servers (HTTP + stdio)

## 星数曲线

```mermaid
xychart-beta
    title "devoidfury/hotdog 星数(近 10 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-12", "2026-12-14", "2026-12-23"]
    y-axis "stars" 23 --> 35
    line [24, 25, 26, 27, 28, 29, 32, 33, 34, 34]
```

2026-11-24 24 → 2026-12-23 34（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `5a3d163f7f79` · [字段定义](../../DATASET.md)*
