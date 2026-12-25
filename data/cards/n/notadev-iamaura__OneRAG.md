# notadev-iamaura/OneRAG

⭐ 127 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/notadev-iamaura/OneRAG) · [官网](https://demo-frontend-production-3c93.up.railway.app/playground) · 个人维护

**在自有文档上构建、对比并核验 RAG 管线的开源项目**

提供 RAG 管线的构建、对比与核验流程：配置检索方式、段落长度、候选数与重排后，最多三组配置并行比较，并核验回答引用的原文位置与检索排名，区分正确答案、指定来源与回答搁置（拒答）。提供 FastAPI 后端、OpenAI 兼容 API、React 网页界面与 CLI 聊天机器人两种形态，支持韩语检索扩展与四语言 CLI，组件（向量库/LLM/重排器/缓存等）可通过环境变量或 YAML 替换。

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

- 同一文档上最多三组 RAG 配置并行对比与批量评估
- 引用原文位置核验与新增失败问题（回归）跟踪
- 检索/LLM/重排器/缓存/GraphRAG 等组件可配置替换
- 提供 OpenAI 兼容 API（/v1/chat/completions 与 /v1/models）

## 适用场景

- 客户支持/产品规格/内部规章文档上做问答检索效果对比
- 评估不同检索方式在韩语文档上的表现
- 为团队部署带引用核验的文档聊天 API

## 场景标签

`RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L42: - **Build** · 문서와 질문을 넣고 검색 방식, 구절 길이, 후보 수, 재정렬을 설정합니다.
> L43: - **Compare** · 최대 세 구성을 나란히 봅니다. 전체 서버에서는 A의 검색 결과를 고정해 모델만 비교할 수도 있습니다.
> L44: - **Verify** · 답변의 원문 위치와 검색 순위를 확인하고 정답, 지정 출처, 답변 보류, 새로 실패한 문항을 따로 봅니다.

## 星数曲线

```mermaid
xychart-beta
    title "notadev-iamaura/OneRAG 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-16", "2026-12-25"]
    y-axis "stars" 124 --> 128
    line [125, 126, 127, 127]
```

2026-11-26 125 → 2026-12-25 127（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `6fdac30c861a` · [字段定义](../../DATASET.md)*
