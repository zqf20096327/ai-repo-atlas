# flamehaven01/Flamehaven-Filesearch

⭐ 109 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/flamehaven01/Flamehaven-Filesearch) · [官网](https://flamehaven.space/work/flamehaven-filesearch/) · 个人维护

**自托管 RAG 文档搜索引擎：本地索引+混合检索+多 LLM 回答**

对本地文档进行索引与解析，检索产物存放在用户自控的基础设施上，通过 Python SDK 或 FastAPI API 提供搜索服务。支持 BM25、语义与混合检索，内置无模型依赖的哈希向量器，可配置 Gemini、OpenAI、Anthropic、Ollama 或 OpenAI 兼容端点生成答案；未配置 LLM 时返回最优段落。提供 Docker 与 pip 两种部署路径，附带 API 密钥权限、配额、OAuth2/OIDC 及针对文档注入的防护机制。README 声明检索质量依赖解析覆盖与语料质量，本地索引本身不保证部署安全。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- BM25、语义与混合检索，附带 search_confidence 置信标注
- 34 种文件格式本地解析（PDF、DOCX、XLSX、LaTeX 等）
- 四类 LLM 后端通过单一环境变量切换，Ollama 可全程本地生成
- 内置 28 项攻击基准可复现，文档防护四道门

## 适用场景

- 私有文档库的本地化全文与语义检索
- 个人知识库/笔记库的问答与段落定位
- 需要 API 密钥与权限控制的团队文档搜索服务

## 场景标签

`RAG` `文档解析` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L19: FLAMEHAVEN FileSearch indexes local documents, stores retrieval artifacts on infrastructure you control, and serves
> L25: - optional answer generation through Gemini, Ollama, OpenAI-compatible, OpenAI, or Anthropic providers
> L53: |**Search modes**|Keyword (BM25), semantic (vectors), and hybrid (both rankings merged), with correction of typing 

## 星数曲线

```mermaid
xychart-beta
    title "flamehaven01/Flamehaven-Filesearch 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-12-04", "2026-12-22", "2026-12-25"]
    y-axis "stars" 108 --> 111
    line [109, 110, 109, 109]
```

2026-11-26 109 → 2026-12-25 109（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `228dd23a6f40` · [字段定义](../../DATASET.md)*
