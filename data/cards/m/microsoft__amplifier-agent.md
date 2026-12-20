# microsoft/amplifier-agent

⭐ 12 · HTML · MIT · 推送 2026-12-19 · [GitHub](https://github.com/microsoft/amplifier-agent) · [官网](https://microsoft.github.io/amplifier-agent/) · 组织维护

**可嵌入应用的 agent 库：替产品承担 agentic 工程**

微软开源的 agent 库，以四种接口交付：Python/TypeScript 库嵌入应用、HTTP 服务暴露 OpenAI 兼容 chat completions API、ACP 可执行文件供支持 Agent Client Protocol 的编辑器调用。开发者指定模型、配置工具、下达任务，agent 推理执行并汇报。支持九家 provider 统一接口（API key、GitHub Copilot/ChatGPT 订阅、本地模型），会话内可切换模型；工具可用应用函数或 MCP 服务器接入，内置文件/shell/搜索/web 工具；支持子 agent 委派、技能加载、历史压缩，会话默认持久化。MIT 许可。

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

- Python/TypeScript 嵌入、HTTP OpenAI 兼容 API、ACP 三种接入面
- 九家 provider 统一接口，会话中切换模型保持对话
- 自建工具与 MCP 服务器接入，含子 agent 委派与上下文压缩
- 集成 skill 引导编码 agent 代为完成集成

## 适用场景

- 为现有 Python/TypeScript 产品添加 agent 能力层
- 通过 HTTP 服务为不支持嵌入的客户端提供 chat completions
- 让 ACP 编辑器将其作为编码 agent 运行
- 从文档构建知识库类应用

## 场景标签

`Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L14: **Amplifier Agent** is a library that you embed in your Python or TypeScript application. Any other application tha
> L39: - **Use the model you want.** Nine providers use one interface. Use an API key, a GitHub Copilot or ChatGPT
> L81: The HTTP face is a separate service. It serves an OpenAI-compatible chat completions API

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/amplifier-agent 星数(近 4 点)"
    x-axis ["2026-12-07", "2026-12-10", "2026-12-13", "2026-12-20"]
    y-axis "stars" 9 --> 13
    line [10, 11, 12, 12]
```

2026-12-07 10 → 2026-12-20 12（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `9d86010d9821` · [字段定义](../../DATASET.md)*
