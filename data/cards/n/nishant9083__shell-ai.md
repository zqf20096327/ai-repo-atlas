# nishant9083/shell-ai

⭐ 15 · TypeScript · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/nishant9083/shell-ai) · [官网](https://www.npmjs.com/package/@shell-ai/cli) · 个人维护

**基于本地模型的终端 AI 编码助手 CLI**

面向终端的 agentic 编码助手，通过 Ollama 或任意 OpenAI 兼容服务器在本地/自控服务器上运行模型，代码不出本机。功能包括读取与编辑文件、执行 shell 命令、多步骤任务清单、ripgrep 搜索、仓库地图、上下文自动摘要、MCP 服务器与自定义命令扩展，以及无头模式的 JSON 输出。每次编辑与命令均需用户批准，破坏性命令被阻断，支持 /undo 回滚。通过 npm 全局安装，2.0 版本目前处于预览状态。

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

- 为本地小模型设计：畸形工具调用修复、无原生工具支持的模型用文本工具格式
- 内置编码工具集：读/精确编辑/glob/grep(ripgrep)/shell 命令/web fetch/子代理
- 安全机制：逐次批准、diff 预览、破坏性命令阻断、/undo 回滚
- 可扩展：MCP 服务器、自定义斜杠命令、hooks、子代理与技能

## 适用场景

- 在终端用本地模型修复测试失败或重构代码
- 敏感代码库中离线使用 AI 编码助手，代码不出本机
- 用无头模式在脚本和 CI 中批量执行提示
- 通过自带基准比较不同本地模型的表现

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: An agentic coding assistant for your terminal that runs on **local models**. Shell AI reads and edits your code, run
> L15: - **Built for local models.**

## 星数曲线

```mermaid
xychart-beta
    title "nishant9083/shell-ai 星数(近 2 点)"
    x-axis ["2026-12-07", "2026-12-29"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-07 15 → 2026-12-29 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `2ab3ac78331b` · [字段定义](../../DATASET.md)*
