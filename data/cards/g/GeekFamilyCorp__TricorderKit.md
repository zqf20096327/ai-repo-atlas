# GeekFamilyCorp/TricorderKit

⭐ 33 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/GeekFamilyCorp/TricorderKit) · [官网](https://geekfamilycorp.com/tricorderkit/) · 组织维护

**给 AI agent 用的本地优先第二大脑工具包**

面向 Claude Code/Cowork 的插件与技能集合：13 个引擎插件、21 个方法技能，围绕本地知识库工作（Ollama/LiteLLM 网关、Neo4j+Qdrant 混合 RAG、SQLite 记忆、Temporal 工作流）。自带治理机制：预推送与 CI 中的密钥扫描、公私边界门、插件 preflight 契约、不可逆操作确认与成本熔断，仓库内含离线基准脚本与 579 个 pytest 测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 13 个 Claude Code 引擎插件 + 5 个方法插件（21 技能），MIT 许可
- 反泄漏门：私有用词按 SHA-256 摘要在内容与路径中匹配，预推送与 CI 双重执行
- 本地优先架构：Ollama/LiteLLM、Neo4j、Qdrant、SQLite、Temporal，重组件为可选 Docker profiles
- 仓库自带离线基准（GraphRAG/时序记忆/去重）与 RAGAS 评测脚本，可 --selftest 复现

## 适用场景

- 在本地构建可审计的多 agent 知识库工作流
- 为 Claude Code 安装 GraphRAG 混合检索或研究类插件
- 防止 agent 会话把私有信息推送到公开仓库
- 用评测脚本调优去重与检索阈值

## 场景标签

`Agent 框架` `知识图谱` `RAG` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L41: Most agent setups are a pile of prompts and scripts that nobody can audit, reproduce, or improve. TricorderKit trea
> L130: Everything is **local-first**: the agent (Claude or a local model via the Ollama/LiteLLM gateway), the knowledge b
> L150: |`plugins/`|**13 engine plugins**, each with a declared preflight contract: `deep-research-core` (autonomous resea

## 星数曲线

```mermaid
xychart-beta
    title "GeekFamilyCorp/TricorderKit 星数(近 3 点)"
    x-axis ["2026-11-11", "2026-11-15", "2026-12-10"]
    y-axis "stars" 31 --> 34
    line [32, 33, 33]
```

2026-11-11 32 → 2026-12-10 33（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `2868578018cb` · [字段定义](../../DATASET.md)*
