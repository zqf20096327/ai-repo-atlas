# matthewyjiang/rho

⭐ 18 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/matthewyjiang/rho) · [官网](https://matthewyjiang.github.io/rho/) · 个人维护

**面向开发者的轻量 Rust agent 编排 CLI**

Rho 是一个用 Rust 编写的 agent harness，提供终端优先的编码代理界面。会话在每用户后台守护进程中运行，退出 TUI 后任务可继续，用 rho --resume 重连；也支持一次性提示（rho run）与确定性多步 workflow 图。内置 read/edit/search/shell/web/skills/workflows 工具，无需配置即可使用；支持 BYO provider（API key 或订阅计划）、跨 provider 的 agent 委派，以及构建 headless Rust agent 的嵌入式 SDK。提供 macOS/Linux 脚本、Windows PowerShell/Scoop、dnf 与 cargo 多种安装途径；Linux 二进制需 glibc 2.28+。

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

- 后台守护进程托管会话，退出 TUI 后任务继续运行
- 多 provider 接入：OpenAI/Kimi/Anthropic/Gemini/Ollama/OpenRouter 等
- 内置编码工具（read/edit/search/shell/web/skills/workflows）零配置
- 嵌入式 SDK 构建无界面 Rust agent，支持显式工具、会话与取消

## 适用场景

- 在终端中运行编码代理完成读取、修改、测试代码的任务
- 跨多个模型 provider 委派和编排子代理
- 用 SDK 构建自己的 headless Rust agent

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L8: Rho is a fast Rust agent harness with a small footprint and opinionated defaults.
> L16: - **Agent orchestration**: Delegate work across providers, including Claude Code agents backed by your Claude subsc
> L17: - **Embeddable SDK**: Build headless Rust agents with explicit providers, tools, sessions, and cancellation.

## 星数曲线

```mermaid
xychart-beta
    title "matthewyjiang/rho 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-12-19", "2026-12-23", "2026-12-24", "2026-12-26"]
    y-axis "stars" 15 --> 19
    line [17, 16, 17, 18, 18]
```

2026-11-27 17 → 2026-12-26 18（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `fbd4b03affae` · [字段定义](../../DATASET.md)*
