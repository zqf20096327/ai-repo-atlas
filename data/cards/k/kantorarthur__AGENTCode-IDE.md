# kantorarthur/AGENTCode-IDE

⭐ 7 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/kantorarthur/AGENTCode-IDE) · [官网](https://agentcode.win) · 个人维护

**为 AI 编码 agent 设计的桌面 IDE：本地/云端多 agent 并行干活**

Tauri 2 桌面 IDE，用于运行和管控多个 AI 编码 agent：每个 agent 在独立 git worktree 工作，任务结束后自动构建、测试、lint，用户审阅 diff 后再接受或合并。提供 agent 树视图、任务看板、文件权限限制、token 成本预估和内置编辑器（语言服务器、调试器、终端）。支持 Ollama/LM Studio 本地模型免账号免 key 运行，也支持 ChatGPT 订阅登录、Anthropic key、OpenRouter/DeepSeek/Gemini/Mistral key。依赖各 agent 的命令行工具（Codex CLI、Claude Code、OpenCode）。提供 Windows/Linux/macOS 安装包及源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个 agent 独立 git worktree，改动经构建/测试/lint 后人工批准
- agent 树视图实时展示任务、辅助 agent 与评审状态
- 通过 Ollama/LM Studio 在本机运行开源模型，无账号无 key
- 任务看板将 Backlog 任务转为 pull request 并由另一 agent 评审

## 适用场景

- 在本地开源模型上并行运行多个编码 agent 且代码不出机器
- 给多个 agent 分配任务并逐一审查合并其改动
- 为不同语言项目（C++、Rust、Python、Go 等）配置 agent 工具链

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: AGENTCode is an agent-friendly desktop IDE built for **open-source agents** and for **ChatGPT, Claude, Gemini, DeepS
> L7: Every agent works in its own git worktree: you give it a task, watch how it works, and when it finishes the IDE buil
> L17: The agent tree shows every agent, the helpers it started and the review of its changes, live, on one screen. Give a

## 星数曲线

```mermaid
xychart-beta
    title "kantorarthur/AGENTCode-IDE 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-26"]
    y-axis "stars" 6 --> 8
    line [7, 7]
```

2026-12-24 7 → 2026-12-26 7（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `dd970e3fda09` · [字段定义](../../DATASET.md)*
