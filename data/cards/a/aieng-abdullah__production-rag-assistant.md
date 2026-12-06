# aieng-abdullah/production-rag-assistant

⭐ 54 · Python · MIT · 推送 2026-10-24 · [GitHub](https://github.com/aieng-abdullah/production-rag-assistant) · [官网](https://groundedai-frontend.onrender.com) · 个人维护

**引用强制校验的 RAG 研究助手：每句回答附可核验出处**

面向法律与学术文档的问答应用：上传 PDF 后由 PyMuPDF 解析、256 字符分块、BM25 与向量混合检索（RRF 融合 + 交叉编码器重排），LLM 仅基于检索片段作答。核心机制是代码级校验门：Pydantic 要求每条声明携带引用并逐字核验引文出现在所引片段中，不通过则拒绝重试（至多两次）；另有独立模型判定每条声明的支持度，来源不足时拒答。提供法律与学术两个工作区配置，支持 Groq→Anthropic→OpenAI 故障切换、多租户隔离与 Docker Compose 自托管。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Pydantic 代码级引用门 + 逐字引文包含校验，违规即拒绝重试
- BM25 ∥ 向量 → RRF → 交叉编码器重排的混合检索管线
- 来源不足时确定性拒答，独立的声明支持度判定模型
- Langfuse 追踪与 Ragas 评测集（8 项对抗用例门禁）

## 适用场景

- 对法规与合同文档提问，要求每句回答可溯源到页码
- 文献综述中跨论文综合，避免编造引用
- 自托管部署处理隐私敏感的文档问答

## 场景标签

`文档问答` `RAG` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L20: **Your RAG research assistant where citations are enforced by code, not requested by prompts.**
> L43: Upload a PDF → ask a question → get an answer where **every factual sentence carries a page-level `[SOURCE N]` cita
> L50: |**4. Validate**|Pydantic requires **every claim** to carry a citation, and checks each quote appears verbatim in t

## 星数曲线

```mermaid
xychart-beta
    title "aieng-abdullah/production-rag-assistant 星数(近 7 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-19", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-06"]
    y-axis "stars" 52 --> 66
    line [65, 56, 55, 54, 53, 54, 54]
```

2026-11-06 65 → 2026-12-06 54（-11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `e8ed8b99e767` · [字段定义](../../DATASET.md)*
