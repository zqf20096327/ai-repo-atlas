# autohandai/code-cli

⭐ 227 · TypeScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/autohandai/code-cli) · [官网](https://www.autohand.ai/code/) · 组织维护

**终端原生 AI 编码 Agent：读代码库、规划并执行修改**

在终端中运行的 AI 编码 Agent：读取项目上下文、规划变更、编辑文件、执行 shell 命令与测试，并在高风险操作前请求确认。支持交互式 REPL（文件提及、斜杠命令、技能、权限模式）与非交互命令模式（CI/CD 中以 JSON 流输出事件），提供 VS Code 扩展与 Zed 的 ACP 接入，并可导入 Claude Code 的设置、技能与会话。附带 Agent SDK（TypeScript/Go/Python/Java/Swift）。运行需 Node.js 22+，从源码构建另需 Bun。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 终端内完成规划、编辑、命令执行与测试的 Agent 循环
- 15+ 模型提供商，含本地 Ollama/llama.cpp/MLX，可用自有 key
- 计划模式先于编辑，权限模式下高风险操作前确认
- autohand import claude 导入 Claude Code 设置/技能/会话

## 适用场景

- 在终端中用自然语言描述需求，让 Agent 规划并修改代码库
- 在 CI/CD 脚本中以非交互模式运行编码任务并消费 JSON 事件流
- 从 Claude Code 迁移已有配置、技能与历史会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10: **A fast, self-improving terminal-native AI coding agent for planning, reflecting, remembering, editing, testing, a
> L34: - **Multi-Provider Support**: Free Fantail model with an Autohand account, or 15+ providers incl. Anthropic, OpenAI
> L12: Autohand Code CLI is a fast, terminal-native AI coding agent that lives where you already work. It reads project co

## 星数曲线

```mermaid
xychart-beta
    title "autohandai/code-cli 星数(近 10 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-28", "2026-12-05", "2026-12-09", "2026-12-17", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-24"]
    y-axis "stars" 218 --> 228
    line [219, 220, 219, 220, 222, 224, 225, 226, 227, 227]
```

2026-11-25 219 → 2026-12-24 227（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `5f794e27a3ab` · [字段定义](../../DATASET.md)*
