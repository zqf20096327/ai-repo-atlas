# fritzprix/libr-agent

⭐ 13 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/fritzprix/libr-agent) · [官网](https://fritzprix.github.io/libr-agent/) · 个人维护 · 中文 README

**本地优先的 agent 桌面运行环境：选模型、装工具、选协作模式**

基于 Tauri（Rust+React+TypeScript）构建的桌面应用，作为本地 agent 操作环境：以 MCP 为互操作层，提供一键安装扩展预设、从 Cursor/VS Code 等导入 MCP 配置、15+ 内置服务器（Workspace/Shell/Browser/Knowledge 等）、打包为技能的多智能体协作模式（pipeline、hub-and-spoke、divide-conquer 等）、定时任务与 HTTP API 远程控制。模型可接云端 API key 或本地 Ollama。提供 Windows/macOS/Linux 安装包及 Linux 无头 CLI。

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

- 以 MCP 为互操作层的桌面 agent 环境（stdio/HTTP/SSE/OAuth 2.1 传输）
- 打包为技能的多种多智能体协作模式（teamwork/divide-conquer/consensus-delegation 等）
- 支持云端 API key 与本地 Ollama 两种模型接入方式
- 会话隔离、上下文压缩、循环防护与文件路径/命令防护

## 适用场景

- 不想手写 JSON 配置文件来管理 MCP 工具的桌面使用
- 在本地离线运行 agent，工作产出以文件形式留在本机
- 用预设协作模式跑研究、起草、评审类的多智能体流程
- 通过定时任务自动生成每日简报

## 场景标签

`多智能体` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L5: > **A local agent operating environment. Select your model, install tools with one click, and choose a coordination 
> L80: ## MCP platform (advanced capabilities)
> L31: |Restricted to one provider model and toolset|**Choose your LLM** (API keys or local Ollama) and your tool stack wi

## 星数曲线

```mermaid
xychart-beta
    title "fritzprix/libr-agent 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-23", "2027-01-02"]
    y-axis "stars" 11 --> 14
    line [12, 13, 13]
```

2026-12-03 12 → 2027-01-02 13（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `9e4ed16ffdbb` · [字段定义](../../DATASET.md)*
