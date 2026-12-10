# nishant9083/shell-ai

⭐ 15 · TypeScript · NOASSERTION · 推送 2026-12-09 · [GitHub](https://github.com/nishant9083/shell-ai) · [官网](https://www.npmjs.com/package/@shell-ai/cli) · 个人维护

**终端里的本地模型编码助手：读改代码、执行命令**

基于 Ollama 或任意 OpenAI 兼容服务器的终端编码助手，可读取和编辑代码、运行 shell 命令、处理多步任务；每次改动前需用户确认并展示 diff，破坏性命令强制拦截，支持 /undo 回退。针对本地小模型做了适配：修复畸形工具调用、为无原生工具支持的模型提供文本工具格式、上下文窗口受限时自动摘要历史轮次。支持 MCP 服务器、自定义命令与 hooks，提供无头模式 JSON 输出用于脚本与 CI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每次编辑与命令需用户批准，破坏性命令强制拦截，/undo 可回退
- 针对本地小模型：修复畸形工具调用、文本工具格式、上下文自动摘要
- 支持 MCP 服务器、自定义命令、hooks、子代理与技能扩展
- 无头模式（sai -p）输出 JSON，可用于脚本和 CI

## 适用场景

- 在本地机器上用开源模型完成代码修复与重构任务
- 让助手分析失败测试并给出修改，逐条确认后应用
- 在脚本或 CI 中以无头模式调用模型处理代码任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: An agentic coding assistant for your terminal that runs on **local models**. Shell AI reads and edits your code, run
> L48: ollama pull qwen3.5:9b

## 星数曲线

```mermaid
xychart-beta
    title "nishant9083/shell-ai 星数(近 2 点)"
    x-axis ["2026-12-07", "2026-12-10"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-07 15 → 2026-12-10 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `1fa759d5604c` · [字段定义](../../DATASET.md)*
