# RGU-Computing/clood

⭐ 17 · Python · 推送 2026-05-01 · [GitHub](https://github.com/RGU-Computing/clood) · [官网](http://cloodcbr.com/) · 组织维护

**面向开发者的微服务化案例推理（CBR）系统框架**

基于微服务架构的通用案例推理（CBR）系统，将检索、复用、修订、保留等 CBR 环节拆分为可独立扩展的服务，通过 REST API 暴露。支持字符串/数值/分类/日期/数组/地理/本体等多种相似度度量，含 USE、SBERT、AnglE 等嵌入相似度（可选）；提供 AngularJS 仪表盘、JWT 认证、OpenSearch 案例库，并新增 /rag 端点执行 CBR-RAG：检索相似案例后调用配置的 LLM 生成新案例。整体以 Docker Compose 容器化环境运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Retrieve/Reuse/Revise/Retain 与 CBR-RAG 的完整 REST API 端点
- 多种相似度度量：BM25、SBERT、AnglE、McSherry、INRECA、本体相似度等
- Docker Compose 提供 Minimal 与 Full Stack 两种启动方式
- JWT 令牌认证与带案例可视化、CSV 导入校验的仪表盘

## 适用场景

- 将现有单架构 CBR 应用迁移到可扩展的微服务部署
- 基于自有案例库搭建检索增强生成（CBR-RAG）服务
- 用仪表盘配置项目、批量导入案例并检索解释

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L10: Case-based Reasoning (CBR) applications have been widely deployed across various sectors, including pharmaceuticals
> L148: /rag | HTTP POST | Performs the CBR-RAG task by retrieving similar cases and using the configured LLM to generate 

## 星数曲线

```mermaid
xychart-beta
    title "RGU-Computing/clood 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-12"]
    y-axis "stars" 15 --> 18
    line [16, 17, 17]
```

2026-12-03 16 → 2026-12-12 17（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `fae3f6bcd469` · [字段定义](../../DATASET.md)*
