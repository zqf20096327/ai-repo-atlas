# MatheusPatricioo/capivara-ia

⭐ 3 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/MatheusPatricioo/capivara-ia) · 个人维护

**在 Godot 3D 世界中生活的自主 AI Agent 水豚**

三部分架构：Godot 4 渲染 3D 世界，Python 大脑运行 Agent 循环（工具调用、联网搜索、绘画、保存发现），Markdown + PostgreSQL/pgvector 存储记忆。机制包括带 Pydantic schema 校验的工具调用、向量+全文混合检索与 RRF/rerank 的 RAG、LLM-as-judge 评测、基于代码的护栏（步数/限额/防伪造来源）、OpenTelemetry 追踪到本地 Langfuse、多 Agent 流程（研究员/审校/画师）、情绪系统与本地语音（Piper/Kokoro/faster-whisper）。需 Python 3.12+、Ollama、Docker Desktop、Godot 4。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 工具调用参数由与模型相同的 Pydantic schema 校验
- RAG 混合检索（向量+全文）带 RRF 与 LLM rerank，另有 FastAPI HTTP API
- OpenTelemetry 追踪导出到本地 Langfuse，含 prompt 版本
- MCP 服务器以只读方式向 Claude Code 等客户端暴露发现、记忆、日记

## 适用场景

- 观看 AI Agent 在 3D 世界中自主搜索并记录发现
- 作为带评测、护栏与可观测性的 Agent 工程参考实现
- 通过 MCP 客户端只读查询 Agent 的记忆与发现
- 本地离线语音对话（TTS+ASR）

## 场景标签

`多智能体` `RAG` `LLM 可观测性` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L22: Capivara IA é uma capivara que vive num pequeno mundo 3D, comandada por um cérebro de IA. Sozinha, ela pesquisa ass
> L40: |**Cérebro**|Python|Roda o loop do agente: decide o que fazer, chama ferramentas (pesquisa na web, desenho, salvar)
> L51: - **LLM:** Ollama (local), atrás da interface `LanguageModel` do domínio, então trocar de provedor é escrever um no

## 星数曲线

```mermaid
xychart-beta
    title "MatheusPatricioo/capivara-ia 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-23"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-14 3 → 2026-12-23 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `abb68e09edfd` · [字段定义](../../DATASET.md)*
