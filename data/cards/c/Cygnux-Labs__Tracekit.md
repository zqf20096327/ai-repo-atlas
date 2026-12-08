# Cygnux-Labs/Tracekit

⭐ 1,018 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/Cygnux-Labs/Tracekit) · [官网](https://cygnuxlabs.com/tracekit) · 组织维护

**为 AI agent 提供工具调用前审计与防篡改签名记录的安全层**

Tracekit 嵌入 agent 的工具调用路径，在每次调用执行前做允许/拒绝/人工审批判定，并由 agent 无法触及的 signer 进程将调用、决策与结果签名进 append-only 哈希链。每次运行导出为 .tkb 文件，任何人在离线或浏览器中即可验证，篡改会在具体记录处标记 TAMPERED。设计参照 Certificate Transparency，含独立 witness 联签。以 Python/TypeScript/Go 验证器与 SDK 提供，MIT 许可，可自托管；集成覆盖 43 个 agent 与框架，其中部分标注为实验性。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 工具调用前策略门控：allow/deny/人工审批，审批绑定精确参数
- agent 不可触及的 signer 生成防篡改哈希链日志，丢失事件成为签名间隙
- .tkb 导出文件支持离线与浏览器内验证，定位到被篡改的具体记录
- 兼容 LangChain/LangGraph、OpenAI Agents SDK、MCP、Claude Code 等多框架

## 适用场景

- 把 agent 接入生产数据库、邮件、支付前设策略门与人工审批
- 向企业客户交付每次运行的离线可验证记录
- 审计编码 agent 过去一周执行过哪些危险命令

## 场景标签

`LLM 可观测性` `网络安全` · 领域:评测与运维

## 证据(README 行号)

> L36: Tracekit sits in the tool-call path, the way a flight recorder sits in a plane:
> L40: |**Stop**|Checks every tool call *before it runs*: allow, deny, or hold it for a person. An approval covers exactly
> L135:  Works with Claude Code, Codex CLI, Cursor and Gemini CLI; the Python and TypeScript SDKs; the OpenAI Agents SDK, 

## 星数曲线

```mermaid
xychart-beta
    title "Cygnux-Labs/Tracekit 星数(近 25 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 561 --> 1065
    line [603, 605, 646, 687, 726, 727, 728, 772, 734, 760, 799, 841, 837, 914, 917, 921, 932, 977, 983, 1020, 1023, 1022, 1019, 1018, 1018]
```

2026-11-08 603 → 2026-12-08 1,018（+415）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `da3f39a436ee` · [字段定义](../../DATASET.md)*
