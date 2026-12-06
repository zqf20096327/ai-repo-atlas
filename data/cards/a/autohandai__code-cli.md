# autohandai/code-cli

⭐ 220 · TypeScript · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/autohandai/code-cli) · [官网](https://www.autohand.ai/code/) · 组织维护

**终端原生 AI 编码 agent：读代码库、规划并执行修改**

运行在终端中的 AI 编码 agent，读取项目上下文、规划变更、编辑文件、运行 shell 命令与测试，风险操作前请求确认。提供交互式 REPL（文件提及、斜杠命令、技能包、权限模式）、非交互命令模式与 JSON 流式输出，支持 Git 自动提交、会话恢复，可导入 Claude Code 的设置、技能与记忆。通过 15+ 模型提供商或自有 API key 使用，附带 VS Code 扩展、Zed/JetBrains ACP 集成与多语言 Agent SDK。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 15+ 提供商及本地 Ollama/llama.cpp/MLX，可用自有 key
- 编辑前规划模式，风险操作前请求批准
- `autohand import claude` 导入 Claude Code 设置、技能与记忆
- 交互 REPL 与命令模式（`--prompt`）含 JSON Lines 事件流输出

## 适用场景

- 在终端里用自然语言让 agent 修改和测试代码
- 在 CI/CD 中以命令模式自动化重复工程任务
- 从 Claude Code 迁移已有配置继续使用
- 通过 SDK 把 agent 能力嵌入自己的工具或编辑器

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10: **A fast, self-improving terminal-native AI coding agent for planning, reflecting, remembering, editing, testing, a
> L12: Autohand Code CLI is a fast, terminal-native AI coding agent that lives where you already work. It reads project co
> L34: - **Multi-Provider Support**: Free Fantail model with an Autohand account, or 15+ providers incl. Anthropic, OpenAI

## 星数曲线

```mermaid
xychart-beta
    title "autohandai/code-cli 星数(近 10 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-21", "2026-11-26", "2026-11-28", "2026-12-05", "2026-12-06"]
    y-axis "stars" 209 --> 221
    line [210, 217, 218, 217, 218, 219, 220, 219, 220, 220]
```

2026-11-06 210 → 2026-12-06 220（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `5edf7091d7ce` · [字段定义](../../DATASET.md)*
