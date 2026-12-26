# Ontos-AI/knowhere

⭐ 4,370 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/Ontos-AI/knowhere) · [官网](https://knowhereto.ai) · 组织维护

**为 AI Agent 与 RAG 准备结构化文档记忆的解析检索基础设施**

Knowhere 是文档智能与检索基础设施：摄取非结构化文件，经解析、层级重建、多模态结构化与图谱构建，输出持久可导航的文档记忆，结果保留文档、章节、页码与关联资产的溯源。按格式路由解析：PDF/PPT 用视觉解析，其余原生解析；支持渐进式摄取（先发布可读基线再后台增强）。检索侧提供 corpus.* 工具与 MCP 接入，外部 Agent 可直接调用；需 Python 3.11+、uv 与 Docker，依赖 Redis、S3 存储与至少一个 LLM 密钥，另有 Cloud 托管 API 版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按格式路由的视觉解析与原生解析，统一 chunk/metadata schema
- 渐进式摄取：先可读可检索，后台完成层级增强
- Agent-native 检索：corpus.* 工具经 MCP 或 HTTP 供内外部 Agent 调用
- 页级溯源引用：文档、章节路径、页码与渲染视觉证据

## 适用场景

- 为 Agentic RAG 构建带层级与溯源的文档记忆
- 处理脏 PDF 与幻灯片，供 Agent 检索问答与修改
- 自托管部署文档摄取与检索后端
- 让外部 Agent 经 MCP 探索语料库并引用可解析证据

## 场景标签

`RAG` `文档解析` `知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L30: **Knowhere is a document intelligence and retrieval infrastructure that turns complex, dirty files into persistent,
> L83: - **Stay agent-neutral**: External agents call the same tools directly through MCP or `POST /v2/retrieval/tools/inv
> L162: - Python 3.11+

## 星数曲线

```mermaid
xychart-beta
    title "Ontos-AI/knowhere 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 4111 --> 4393
    line [4134, 4144, 4158, 4182, 4200, 4216, 4227, 4242, 4255, 4267, 4280, 4310, 4311, 4315, 4319, 4329, 4283, 4296, 4308, 4315, 4301, 4314, 4322, 4326, 4342, 4352, 4370]
```

2026-11-27 4,134 → 2026-12-26 4,370（+236）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `e86cd77ad329` · [字段定义](../../DATASET.md)*
