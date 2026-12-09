# quantamixsol/graqle

⭐ 32 · Python · NOASSERTION · 推送 2026-12-05 · [GitHub](https://github.com/quantamixsol/graqle) · [官网](https://graqle.com) · 组织维护

**为 AI agent 构建持久组织知识图谱并做决策前置校验的工具**

将代码库、文档、政策与决策记录转换为持久化知识图谱，供多个 agent 会话共享（通过 MCP 服务器与薄 relay 降低每会话内存占用）；提供 Decision Assurance Gate 在 agent 执行动作前输出 EXECUTE/REPLAN/HOLD/REJECT/ESCALATE 五种判定，决策以签名、哈希链溯源事件记录，可导出 W3C PROV-O 并用 SHACL 校验。支持 13 种 LLM 后端与完全离线运行，本地优先、无遥测。决策门默认关闭，需自行配置阈值与签名密钥。分为 Free/Pro/Team/Enterprise 付费版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将代码、文档、政策与决策转为持久知识图谱，团队 agent 经 MCP 共享同一图谱
- Decision Assurance Gate 五级判定（EXECUTE/REPLAN/HOLD/REJECT/ESCALATE）并留签名溯源记录
- 支持多种 LLM 后端（Anthropic/OpenAI/AWS Bedrock/Ollama/Gemini）及完全离线
- 本地优先、无遥测，签名发布与 SBOM

## 适用场景

- 为 Claude Code、Cursor 等 AI 编码工具接入组织级持久记忆
- 在 agent 执行动作前做政策与证据校验并留存可审计记录
- 团队多 agent 会话共享同一知识图谱以减少内存与重复学习
- 为欧盟 AI Act 合规文件准备审计与证据导出

## 场景标签

`Agent 记忆` `知识图谱` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L1: GraQle — persistent organisational intelligence for AI agents.
> L20: 1. **Remembers.** Turns your code, documents, policies and decisions into one connected knowledge graph that lasts 
> L21: 2. **Checks.** Before an agent acts, the Decision Assurance Gate checks the action and answers **EXECUTE, REPLAN, H

## 星数曲线

```mermaid
xychart-beta
    title "quantamixsol/graqle 星数(近 2 点)"
    x-axis ["2026-11-10", "2026-12-09"]
    y-axis "stars" 31 --> 33
    line [32, 32]
```

2026-11-10 32 → 2026-12-09 32（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `d72d5782ba18` · [字段定义](../../DATASET.md)*
