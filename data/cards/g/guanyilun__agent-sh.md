# guanyilun/agent-sh

⭐ 68 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/guanyilun/agent-sh) · [官网](https://agent-sh.dev) · 个人维护

**可组合 agent 运行时：任意前端搭配任意 agent 后端**

agent-sh 是以事件总线内核为中心的可组合 agent 运行时。自带基于 node-pty 的终端前端：普通 shell 行为不变，行首键入 `>` 即与 agent 对话，agent 可获取 cwd、上一条命令及其输出。内置轻量 agent `ash` 兼容任意 OpenAI-compatible API，也可通过三个内置桥接托管 pi、claude-code 或 opencode 作为后端。扩展机制支持注册工具、内容转换、slash 命令与主题；同一运行时还驱动独立 TUI 前端 ashi 与第三方桌面 GUI asHub。需 Node.js 22+，Windows 经 WSL 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 前端与 agent 后端解耦，可自由组合，共享同一扩展层
- 内置 ash 兼容任意 OpenAI-compatible API，注册 openrouter/openai/deepseek/ollama 等内置 provider
- 提供 pi-bridge、claude-code-bridge、opencode-bridge 托管第三方编码 agent
- createCore 提供无头内核，可嵌入自己的前端

## 适用场景

- 在常驻终端里一键唤起 agent 解释报错、起草 commit message
- 保留现有 claude-code/pi/opencode 工作流，仅更换终端载体
- 通过 OPENAI_BASE_URL 接本地模型服务驱动终端 agent

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L6: A composable agent runtime — pair any frontend with any agent backend, over one shared extension layer.
> L22: **The agent behind `>` is swappable — the terminal stays the same.** Out of the box it's **`ash`**, agent-sh's own 
> L181: At agent-sh's center is a pure kernel — a typed event bus, a named-handler registry, and an extension loader — tha
> L183: The frontend and the agent backend are both just components on the bus, so you **mix and match** them freely — wir

## 星数曲线

```mermaid
xychart-beta
    title "guanyilun/agent-sh 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-17", "2027-01-02"]
    y-axis "stars" 66 --> 69
    line [67, 68, 68]
```

2026-12-03 67 → 2027-01-02 68（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `37259bf91c35` · [字段定义](../../DATASET.md)*
