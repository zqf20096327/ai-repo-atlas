# Association-DataRing/Louis

⭐ 32 · TypeScript · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/Association-DataRing/Louis) · [官网](https://louis.data-ring.net) · 组织维护

**法律行业可自托管的开源 AI 编排器：BYOK + RAG + 多智能体**

由 Association DataRing 开发的开源（AGPL-3.0，Alpha 状态）法律行业 AI 应用原型：以主 Agent 调度专业化子 Agent（研究、Légifrance、起草、校对、引用）的编排器架构产出回答，每个 Agent 使用部署者自己的 API key 与自选模型，并附 Agent 贡献审计日志。功能含 Légifrance/PISTE 检索、Pappers 企业查询、基于 pgvector 的自有文档 RAG、PDF→Markdown 转换、可插拔 OCR、文档信封加密（XChaCha20 DEK）、可点击引用高亮、DOCX 文档生成与编辑、表格化尽调分析、法英双语界面与单租户项目协作。README 自称 v0.1/v0.2 处于探索阶段，接口未稳定。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 多智能体编排：Maestro 统领研究/检索/起草/校对/引用等专职 Agent，四组预设
- 自托管主权架构：用户自备 key，数据不经 DataRing，文档 S3 加密存储
- pgvector RAG 支持任意兼容 embedding 端点，可全本地运行
- Légifrance (PISTE) 与 Pappers 工具链及可点击精确引用高亮

## 适用场景

- 律所自托管部署，用自有模型与 key 分析客户案卷而不外发数据
- 对法国法律法规与判例做带出处的法律问答与引用核验
- 尽职调查中批量导入文档做表格化分析
- 起草催告函等法律文书并生成 DOCX/PDF

## 场景标签

`多智能体` `RAG` `文档问答` · 领域:Agent 开发

## 证据(README 行号)

> L198: **orchestrateur** : une architecture où plusieurs agents IA — chacun
> L224: auto-hébergé via Ollama / vLLM). Louis enchaîne automatiquement les
> L227: dans vos propres documents (RAG pgvector).

## 星数曲线

```mermaid
xychart-beta
    title "Association-DataRing/Louis 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-12", "2026-12-24", "2026-12-31", "2027-01-02"]
    y-axis "stars" 28 --> 33
    line [29, 30, 31, 32, 32]
```

2026-12-03 29 → 2027-01-02 32（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `8217a2706d67` · [字段定义](../../DATASET.md)*
