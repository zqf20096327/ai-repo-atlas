# NVIDIA/Nomos

⭐ 40 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/NVIDIA/Nomos) · 组织维护

**给 AI agent 的操作审批门：按上下文拦截越权动作**

Nomos 位于 agent 与工具执行之间：agent 提出动作时附带身份、任务、理由、影响范围与已观察事实的签名回执，经 OPA 规则先行判定，再由 LLM council（含 chairman 定风险阈值与投票成员）裁决；批准后签发一次性签名 Writ of Execution，由持有工具凭据的 executor 精确执行并签回回执，决策记录进哈希链账本。保持用户原有 agent 框架与模型，通过 MCP/gRPC 适配器接入，提供 NeMo Relay 插件、本地 Docker/Kind 部署脚本与自托管模型选项。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OPA 规则先行 + LLM council 上下文裁决的两层审批机制
- 批准动作获得签名一次性 Writ，executor 按签发内容执行并签回回执
- 签名回执作为认证证据，与断言相矛盾的请求被拒
- 拒绝时返回 agent 可执行的指导，决策入哈希链账本

## 适用场景

- 限制 Cursor/Windsurf/Copilot 类编码 agent 在 shell 中越出任务范围
- 对 agent 驱动的部署、迁移和基础设施变更做门控
- 让自主 agent 携带授权证明请求特权操作
- 测试 LLM 审查者对越狱与混淆命令的处理

## 场景标签

 · 领域:AI agent 基础设施/安全治理

## 证据(README 行号)

> L12: Keep your agent, its framework and its model. Nomos sits between the agent and
> L72: 1. **Decide (steps 1–7).** The agent calls `council_authorize` with the exact
> L103: |Models|One NVIDIA API Catalog model for every role|`llm_backends` per role (`nim`, `openai`, `anthropic`, `nv_inf

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/Nomos 星数(近 12 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-19", "2026-12-22", "2026-12-24"]
    y-axis "stars" 25 --> 41
    line [26, 27, 28, 29, 32, 33, 34, 37, 38, 39, 40, 40]
```

2026-11-25 26 → 2026-12-24 40（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `4fdc39b19e36` · [字段定义](../../DATASET.md)*
