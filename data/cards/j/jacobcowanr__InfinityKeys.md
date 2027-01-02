# jacobcowanr/InfinityKeys

⭐ 12 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/jacobcowanr/InfinityKeys) · [官网](https://infinitykeys.app) · 个人维护

**本地 AI 网关与加密密钥库：一个密钥供 coding agent 使用并自动故障转移**

开源的本地 AI 网关与加密 API 密钥库，支持 macOS、Windows、Linux。用户将 coding agent 指向一个 ik-… 通用密钥与本地端点（127.0.0.1:8790），网关从加密库注入真实 provider 密钥，provider 请求被限流或额度耗尽时在同一请求内按 fallback 链重试下一个兼容路由。提供 scoped 可撤销的 agent 密钥（限额/过期/预算）、MCP get_secret 审批策略、审计跟踪、密钥轮换与泄漏扫描，以及独立的浏览器加密 Web Vault。提供桌面安装包，也可从源码构建（需 Node.js 24+）。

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

- 同一请求内 provider 密钥自动故障转移（fallback 链重试）
- /anthropic 与 /gemini 路由在 Anthropic Messages、Gemini API 与 OpenAI Chat Completions 格式间转换
- scoped 通用密钥：provider/model 限制、过期、预算与审批策略
- 发现已安装的 Ollama 模型并运行本地 text/vision 管线

## 适用场景

- 让 Claude Code、Codex CLI 等 agent 用一个密钥访问多个 provider
- provider 限流或欠费时会话不中断
- 把真实 provider 密钥从 agent 配置中移除
- 避免托管推理账单，路由到本地 Ollama 模型

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7: InfinityKeys is an **open-source AI gateway and encrypted API key vault** for macOS, Windows, and Linux. Point your 
> L63: Agents talk to one local gateway (`127.0.0.1:8790`) using a single `ik-…` key. The gateway injects the real provide
> L21: |**Stop swapping API keys mid-session**|Route OpenCode, Hermes Agent, Claude Code, Codex CLI, Gemini CLI or compati

## 星数曲线

```mermaid
xychart-beta
    title "jacobcowanr/InfinityKeys 星数(近 7 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-27", "2026-12-28", "2027-01-02"]
    y-axis "stars" 2 --> 13
    line [3, 6, 8, 9, 10, 12, 12]
```

2026-12-13 3 → 2027-01-02 12（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `6da3ac436ccb` · [字段定义](../../DATASET.md)*
