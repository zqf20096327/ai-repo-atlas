# directionally-local/autopilot

⭐ 224 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/directionally-local/autopilot) · [官网](https://directionallylocal.com/autopilot) · 组织维护

**开源终端编码 agent 与 SDK，可用自有 key 接入 25+ 模型提供商或本地模型**

TypeScript 编写的终端编码 agent 与 SDK，由 dl 安装器安装，也可通过 npm、Homebrew 或 npx 独立使用。支持 OpenRouter、OpenAI、DeepSeek、Anthropic、Ollama 等提供商的 bring-your-own-key 模式，调用直达所选提供商；也提供每周免费 token 的 GitHub 登录免费层。提供沙盒子代理、Plan/Edit/Auto 模式、破坏性操作守卫与 /undo、凭据文件读取确认、本地网络访问拦截、SQLite+嵌入的跨会话记忆、LSP+MCP 扩展，以及 headless SDK（createAgentSession API 与 JSONL-over-stdio RPC）。检测到 ≥24GB Nvidia GPU 时可由 dl 部署 vLLM 运行本地模型。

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

- bring-your-own-key 接入 OpenRouter、OpenAI、DeepSeek、Anthropic 等 25+ 提供商，调用不经代理
- 沙盒子代理（subagents）与权限检查、凭据文件读取确认、本地/内网地址访问拦截
- Plan/Edit/Auto 三模式与不可逆操作守卫、仓库外恢复点与 /undo
- headless SDK 提供 createAgentSession API 与 JSONL-over-stdio RPC；支持 vLLM 本地模型后端

## 适用场景

- 在终端里用自有 API key 驱动编码 agent 完成代码修改任务
- 用多代理协调处理需要独立研究子任务的工作
- 在自有 Nvidia GPU 上通过 vLLM 运行本地模型并接入编码 agent
- 通过 SDK 以编程方式在自有工具中嵌入 agent 会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L13:  The open-source coding agent inside dl. It doesn't ask permission.
> L30: On the free tier, model calls go through Directionally Local's free tier service to its model host; it keeps usage 
> L46: - **Subagents** — By default, the coordinator assesses substantial tasks for independent research and may delegate 
> L64: - **Headless SDK** — Programmatic `createAgentSession` API and JSONL-over-stdio RPC mode for building on top of aut

## 星数曲线

```mermaid
xychart-beta
    title "directionally-local/autopilot 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-16", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 221 --> 226
    line [222, 223, 225, 224, 224]
```

2026-12-04 222 → 2027-01-02 224（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `d9f06b96ba08` · [字段定义](../../DATASET.md)*
