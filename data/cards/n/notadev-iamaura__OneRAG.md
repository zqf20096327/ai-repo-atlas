# notadev-iamaura/OneRAG

⭐ 127 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/notadev-iamaura/OneRAG) · [官网](https://demo-frontend-production-3c93.up.railway.app/playground) · 个人维护

**面向开发者的 RAG 管线构建与评测对比平台**

基于 FastAPI 的开源 RAG 项目，核心流程为 Build（配置检索方式、分块、重排）→ Compare（最多三个配置并排对比，支持固定检索仅对比模型）→ Verify（核对答案的原文引用位置与检索排名、答案拒答与回归项）。检索管线包含查询路由、扩展、混合检索、缓存、重排、生成与 PII 后处理，各组件可经环境变量或 YAML 替换。提供 Docker 全功能 API 服务器（Weaviate）与免 Docker 的本地 CLI 聊天（ChromaDB）两种运行方式，另含 React Web UI、OpenAI 兼容 API 与 Playground 在线体验。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Build-Compare-Verify 工作流：多配置并排对比与原文引用核验
- 检索 Provider、LLM、重排器、缓存等组件均可一行环境变量/YAML 替换
- 提供 OpenAI 兼容 API（/v1/chat/completions、/v1/models）与 React Web UI
- easy-start CLI 支持 4 种语言且可经 Ollama 免 API key 本地运行

## 适用场景

- 用自己的文档对比不同检索方案与模型的效果
- 上线前核验回答引用是否对应原文并发现回归
- 搭建韩语场景的客户支持或产品规格问答系统

## 场景标签

`RAG` `模型评测` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L42: - **Build** · 문서와 질문을 넣고 검색 방식, 구절 길이, 후보 수, 재정렬을 설정합니다.
> L159: |카테고리|선택지|변경 방법|
> L171: ## RAG 파이프라인

## 星数曲线

```mermaid
xychart-beta
    title "notadev-iamaura/OneRAG 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-11-27", "2026-12-16", "2026-12-19"]
    y-axis "stars" 124 --> 128
    line [125, 126, 127, 127]
```

2026-11-20 125 → 2026-12-19 127（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `4d28240e23d3` · [字段定义](../../DATASET.md)*
