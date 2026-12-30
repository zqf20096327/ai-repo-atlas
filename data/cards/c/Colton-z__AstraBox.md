# Colton-z/AstraBox

⭐ 18 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/Colton-z/AstraBox) · [官网](https://www.astrabox.ai) · 个人维护 · 中文 README

**自托管平台：在自己基础设施上以托管方式运行 Claude Code 等 Agent 程序**

AstraBox 是一个开源、自托管的 Agent 运行平台：将用户已使用的 Agent 程序（Claude Code、Codex、DeepSeek Harness、Pi、Hermes）作为云 Agent 在自有基础设施上运行，并托管沙箱、流式输出、状态与凭据。核心机制包括预置温热沙箱实现快速启动、原生会话持久化并在沙箱丢失后恢复、出口边界注入受保护凭据、内置 LiteLLM 模型网关与 Casdoor 团队登录。通过 Web 控制台、HTTP API、CLI、MCP、定时任务、webhook 与消息平台触发 Agent。要求 Linux 主机或 WSL 2 运行 Docker Engine 26.0+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在隔离沙箱中运行原版 Agent 程序，保留其原生工具与会话格式
- 内置 LiteLLM 模型网关，支持 Anthropic、OpenAI 兼容或本地模型服务
- 预集成 Casdoor 提供 OIDC、组织与角色的团队登录
- 提供 astrabox CLI 与 MCP 工具，支持配置即代码（astrabox.yaml）

## 适用场景

- 在自有服务器上托管团队共享的云端 Agent
- 通过 Slack/Discord/Telegram 等消息平台触发自动化任务
- 用 CLI 或编码 Agent 以 JSON 输出方式操作部署
- 为个人搭建带记忆与 Skills 的长期助手工作区

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L23: AstraBox runs the Agent programs you already use (Claude Code, Codex,
> L107: - **Model gateway** — LiteLLM is bundled
> L117: - **Isolated sandboxes** — OpenSandbox

## 星数曲线

```mermaid
xychart-beta
    title "Colton-z/AstraBox 星数(近 5 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-09", "2026-12-20", "2026-12-30"]
    y-axis "stars" 16 --> 19
    line [17, 18, 17, 18, 18]
```

2026-12-01 17 → 2026-12-30 18（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `6a7055b995cd` · [字段定义](../../DATASET.md)*
