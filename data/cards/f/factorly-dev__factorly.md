# factorly-dev/factorly

⭐ 24 · Go · GPL-3.0 · 推送 2026-11-01 · [GitHub](https://github.com/factorly-dev/factorly) · [官网](https://factorly.com) · 组织维护

**给 agent 工具链的本地运行时：管调用、藏凭证、留审计**

以本地运行时形态管理 agent 工具链：用一份配置定义并组合工具，把 MCP server、REST API 与 CLI 命令统一暴露给 agent；调用时从加密 vault 解析凭证引用，agent 只拿到工具响应而不接触密钥；支持按步骤策略的工作流与全量日志审计。内置 40+ 服务蓝图（GitHub、Slack、Stripe 等 41 services 蓝图），提供 Web UI 测试工具。以 brew/npm/pip/go 多渠道分发，Go 实现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 加密 vault 在调用时解析凭证，agent 永不持有密钥
- 一份配置统一 MCP、REST 与 CLI 三种协议，40+ 蓝图
- 带逐步策略的确定性工作流组合
- 全量审计日志与内置治理（策略/日志/vault）

## 适用场景

- 让本地 agent 安全调用 GitHub/Slack/Stripe 等服务而不暴露 API key
- 把已有 MCP server 包一层统一接入与治理
- 为团队工具调用建立可审计的执行记录

## 场景标签

 · 领域:AI 基础设施/agent 工具链

## 证据(README 行号)

> L23: Factorly is a local runtime for agent tool chains. It manages tool calls, injects credentials from an encrypted vau
> L21: MCP servers, REST APIs, and CLI commands in one config, one UI, one audit log.

## 星数曲线

```mermaid
xychart-beta
    title "factorly-dev/factorly 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 23 --> 25
    line [24, 24]
```

2026-11-22 24 → 2026-12-21 24（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `df574df678b8` · [字段定义](../../DATASET.md)*
