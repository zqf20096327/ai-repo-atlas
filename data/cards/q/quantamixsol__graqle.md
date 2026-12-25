# quantamixsol/graqle

⭐ 32 · Python · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/quantamixsol/graqle) · [官网](https://graqle.com) · 组织维护

**为 AI agent 提供组织级持久知识图谱与决策把关**

将代码、文档、策略与决策构建为持久知识图谱，供多个 agent 会话共享，通过 MCP 服务器接入 Claude Code、Cursor 等 IDE 工具。核心机制是决策保证门（Decision Assurance Gate）：agent 执行动作前按授权、一致性、置信度、轨迹等维度检查，输出 EXECUTE/REPLAN/HOLD/REJECT/ESCALATE 五种裁决并写入签名哈希链审计记录，可导出 W3C PROV-O。门默认关闭，需自行配置全部阈值与密钥，无内置默认值；Neo4j 后端支持懒加载。提供 Python 包与 CLI。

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

- 决策保证门输出五类裁决并生成签名、哈希链的可审计记录
- 共享图谱服务器 + 轻量 relay，多 agent 会话共用一份记忆并各自持有权限与文件
- 13 类模型后端，支持 Anthropic/OpenAI/Bedrock/Ollama/Gemini 或完全离线
- 本地优先、无遥测；服务器默认要求认证，发布物 Sigstore 签名并附 SBOM

## 适用场景

- 让团队多个 AI agent 共享同一份组织知识与决策记忆
- 在 agent 执行高风险动作前做策略授权与证据一致性把关
- 为受监管场景留存可审计的 agent 决策证据链

## 场景标签

`Agent 记忆` `知识图谱` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L20: 1. **Remembers.** Turns your code, documents, policies and decisions into one connected knowledge graph that lasts 
> L22: 3. **Shares.** One graph serves a whole team of agents - Claude Code, Cursor, Codex, Copilot - each with its own pe

## 星数曲线

```mermaid
xychart-beta
    title "quantamixsol/graqle 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 31 --> 33
    line [32, 32]
```

2026-11-26 32 → 2026-12-25 32（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `3eb0efcad531` · [字段定义](../../DATASET.md)*
