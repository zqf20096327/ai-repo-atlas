# miantiao-me/ada

⭐ 383 · Go · MIT · 推送 2026-12-29 · [GitHub](https://github.com/miantiao-me/ada) · [官网](https://ada.agi.li) · 个人维护

**给开发者的无头编码 agent：CLI/CI/ACP 一体运行**

单个 Go 二进制的无头编码 agent：可从 ADE 经 ACP 启动、在 shell 中执行任务，或向 CI 作业流式输出 JSON 事件；由同一二进制统一管理会话、工具与权限，内置 MoeJS JavaScript 插件与 Codemode。默认模型为 deepseek/deepseek-flash，可用 DEEPSEEK_API_KEY 或 --model/--model provider/model 更换，支持会话中切换模型。安全机制包括 Landlock/Seatbelt 可选沙箱、diff 预览审批与权限规则、rewind 分支回溯，并支持并行/后台/git worktree 子 agent 及 MCP、skills、hooks 扩展。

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

- 单 Go 二进制覆盖 CLI、CI JSON 事件流与 ACP v1/v2 编辑器接入
- 接入 Anthropic、OpenAI、Gemini、DeepSeek、OpenRouter、Ollama、LM Studio 及 models.dev 上的提供商，支持会话中切换
- 可选 Landlock (Linux)/Seatbelt (macOS) 沙箱与 diff 预览、权限规则、rewind 分支
- 支持 MCP servers、skills、自定义命令、hooks 与 JavaScript 插件扩展

## 适用场景

- 在 CI 作业中以 JSON 事件流方式自动化运行编码任务
- 从 shell 直接执行 agent 任务或接入 ADE 编辑器
- 用 ChatGPT/Grok 订阅登录（ada login codex/grok）替代 API key 驱动 agent

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Ada is a headless coding agent. Launch it from an ADE over ACP, run a task from your shell, or stream JSON events to
> L59: - **Any model.** Anthropic, OpenAI, Gemini, DeepSeek, OpenRouter, Ollama, LM Studio, and every provider on models.d
> L66: - **Automation.** Read a prompt from stdin, stream JSON events or connect an editor over ACP v1 or v2.

## 星数曲线

```mermaid
xychart-beta
    title "miantiao-me/ada 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-31"]
    y-axis "stars" 377 --> 384
    line [378, 383]
```

2026-12-28 378 → 2026-12-31 383（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `74f336914a6f` · [字段定义](../../DATASET.md)*
