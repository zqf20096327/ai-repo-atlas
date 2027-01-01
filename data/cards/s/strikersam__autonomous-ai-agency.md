# strikersam/autonomous-ai-agency

⭐ 17 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/strikersam/autonomous-ai-agency) · [官网](https://autonomous-ai-agency.strikersam.workers.dev/home/) · 个人维护

**自托管多 Agent 自治公司平台：本地模型优先、带审批护栏**

自托管的多 Agent 工作平台：粘贴网站 URL 后先做确定性 SEO/GEO/安全审计，再由 CEO Agent 协调专家 Agent 以 plan → execute → verify 循环写代码、跑测试、开 PR；PR 需 CI 通过且独立校验器放行才自动合并，花钱、动密钥和删除数据的操作先挂起等审批。每个 LLM 调用经统一路由器，本地模型优先（Ollama/LM Studio/vLLM），按隐私模式决定是否回落到免费云 provider。SQLite 单进程运行，提供 AI 网关、SAM 语音/对话入口与可复用的 agent harness。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一 AI 网关：兼容 OpenAI/Anthropic/Ollama 接口，本地优先路由与 provider failover
- 审批门、kill switch、每 Agent 日花费上限、canary 凭据、策略引擎与审计轨迹等治理机制
- 持久化执行：SQLite/MongoDB 运行记录、租约与围栏令牌、崩溃后跨 worker 恢复
- 可独立安装的 harness：70+ 技能、子 Agent、斜杠命令，兼容 Claude Code/Codex/Cursor/Gemini CLI

## 适用场景

- 在自己的服务器上 24×7 运行自治编码 Agent 团队，产出 PR 并自动合并
- 为网站生成 SEO/安全审计报告与定价的问题清单
- 通过隐私模式让全部 LLM 调用不出本机
- 把 harness 安装到任意仓库为现有 Agent 工作流补充纪律规则与技能

## 场景标签

`多智能体` `编码 Agent` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L112: |`proxy.py`, `handlers/`, `router/`, `packages/`|The AI gateway: OpenAI / Anthropic / Ollama surfaces, auth, model
> L126: |**AI gateway**|Drop-in OpenAI `/v1/*`, Anthropic `/v1/messages` and Ollama `/api/*`; local-first, task-aware rout

## 星数曲线

```mermaid
xychart-beta
    title "strikersam/autonomous-ai-agency 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-07", "2026-12-18", "2026-12-31", "2027-01-01"]
    y-axis "stars" 12 --> 18
    line [13, 14, 15, 17, 17]
```

2026-12-02 13 → 2027-01-01 17（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `3a0cfc439ff8` · [字段定义](../../DATASET.md)*
