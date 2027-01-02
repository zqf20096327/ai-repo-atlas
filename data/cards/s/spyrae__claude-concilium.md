# spyrae/claude-concilium

⭐ 15 · JavaScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/spyrae/claude-concilium) · [官网](https://futurecraft.pro/blog/claude-concilium-multi-agent-code-review/) · 个人维护

**让 Claude Code 通过 MCP 并行咨询多个 LLM 获取第二意见的框架**

基于 MCP 协议的多智能体咨询框架，为 Claude Code 提供向 OpenAI、Gemini、Qwen、DeepSeek 等外部 LLM 并行征询意见的能力。每个 MCP 服务器封装一个 CLI 工具（codex/gemini/qwen），主要提供商通过 OAuth 认证无需 API key。支持并行咨询 2 个以上 agent、按提供商错误类型（配额超限/认证过期/模型不支持等）触发回退链、对比多模型回复找出共识并迭代。各服务器可独立使用，支持 Docker 运行与自定义扩展。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 并行咨询 2+ AI agent 并综合多模型回复
- 按错误类型触发回退链（Qwen → DeepSeek），检测 QUOTA_EXCEEDED/AUTH_EXPIRED 等结构化错误
- 主提供商走 CLI OAuth 认证，无需 API key
- 各 MCP 服务器可独立使用，支持 Docker 部署

## 适用场景

- 代码审查时让多个模型并行给出意见再对比共识
- 架构决策陷入分歧时征求第二、第三意见
- bug 卡住多轮后让全部可用 agent 会诊
- 安全审查中结合多模型意见并人工复核

## 场景标签

`多智能体` `代码审查` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L14: **Multi-agent AI consultation framework for Claude Code via MCP.**
> L31: Concilium runs parallel consultations with multiple LLMs through standard MCP protocol. Each LLM server wraps a CLI

## 星数曲线

```mermaid
xychart-beta
    title "spyrae/claude-concilium 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-27", "2027-01-02"]
    y-axis "stars" 13 --> 16
    line [14, 15, 15]
```

2026-12-04 14 → 2027-01-02 15（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `aa308b87b0c6` · [字段定义](../../DATASET.md)*
