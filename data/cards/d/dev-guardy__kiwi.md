# dev-guardy/kiwi

⭐ 3 · TypeScript · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/dev-guardy/kiwi) · 组织维护 · 中文 README

**为组织的文档生成并持续维护带逐行引用的自托管 AI wiki**

KiWi 是自托管的开源 AI wiki 与检索引擎：agent 读取法规、标准、报告、扫描件等来源，生成每行带引用的 wiki 页面，并在另一次调用中逐行核验；来源出新版时只改写受影响的行。人与 LLM 助手经 MCP 或 REST 用同一搜索引擎查询，权限跟随提问者。检索用 BM25、passage embedding 加 cross-encoder 重排。文档支持 PDF、Office、HWP/HWPX、网页与图像，界面提供英文与韩文。部署需 Docker Compose 与约 4 GB 内存，模型可接 OpenRouter、OpenAI、Ollama 或 vLLM 等自建服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每行带引用，无出处或数字无来源的行在发布前被移除
- 来源新版本到达时对齐比对，仅改写引用了变更内容的行
- BM25 与 passage embedding 加 cross-encoder 重排的统一搜索，经 MCP server 与 REST API 提供
- 支持 PDF/Word/PowerPoint/Excel/HWP/HWPX/网页/图像，表格恢复、扫描件由视觉模型读取

## 适用场景

- 把法规、标准、内部报告编译成持续更新的知识库 wiki
- 在隔离网络内用自有 GPU 上的 vLLM 运行不外呼的 RAG 服务
- 让团队与 LLM 助手通过同一搜索入口按权限查询文档
- 韩文/英文双语的 HWP 等文档知识管理

## 场景标签

`知识库管理` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L24: KiWi is an open-source AI wiki and search engine for retrieval-augmented generation (RAG). You give it sources of a
> L28: the lines that relied on them. People and LLM assistants then search the pages and the sources through one engine,
> L42:  cross-encoder; an MCP server and a REST API that answer with the permissions of the person asking.

## 星数曲线

```mermaid
xychart-beta
    title "dev-guardy/kiwi 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-24 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `d6bf7dc8ca2b` · [字段定义](../../DATASET.md)*
