# arthurpanhku/DocSentinel

⭐ 94 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/arthurpanhku/DocSentinel) · 个人维护

**面向安全团队的 AI SSDLC 评估平台：自动分析文档并产出风险与整改**

DocSentinel 定位为证据驱动的 AI SSDLC 控制平面，由 React 控制台、FastAPI 服务与 MCP/A2A 代理网关组成。它解析 PDF/Word/Excel/PPT 等文档，调用 LangGraph 编排的六个阶段化 AI agent（需求、设计、开发、测试、部署、运维），输出分级安全风险、ISO 27001/PCI DSS 等合规缺口与整改步骤；内置 RAG 知识库（Chroma）供策略文档检索。Agent 输出仅作为提案，经确定性策略校验后仍需人工审批。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多格式文档解析为统一格式并做安全问卷/报告自动评估
- STRIDE/DREAD 威胁建模与威胁证据 critic（supported/contradicted/insufficient_evidence 判定）
- RAG 知识库按 SSDLC 阶段分集合检索，持久化于 Chroma
- MCP 与 A2A 双协议网关，agent 输出不含审批权限，保留人工放行

## 适用场景

- 上传安全问卷与设计文档，自动产出风险清单与合规缺口
- 在需求与设计阶段提前做威胁建模，减少发布前评审压力
- 通过 MCP 将安全评估能力接入 Claude Desktop/Cursor 等编码 agent
- 上传组织内部安全策略构建 RAG 知识库以统一评估口径

## 场景标签

`网络安全` `RAG` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L26: **DocSentinel** is an evidence-driven **AI SSDLC control plane** for security
> L51: - **Multi-format input**: PDF, Word, Excel, PPT, text — parsed into a unified format for the LLM.
> L53: - **Multiple LLMs**: Use OpenAI, Claude, Qwen, or **Ollama** (local) via a single interface.

## 星数曲线

```mermaid
xychart-beta
    title "arthurpanhku/DocSentinel 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-26"]
    y-axis "stars" 89 --> 95
    line [90, 92, 93, 94, 94]
```

2026-11-27 90 → 2026-12-26 94（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `4547d4823c37` · [字段定义](../../DATASET.md)*
