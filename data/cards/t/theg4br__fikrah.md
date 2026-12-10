# theg4br/fikrah

⭐ 3 · Python · 推送 2026-11-28 · [GitHub](https://github.com/theg4br/fikrah) · [官网](fekraa.tech) · 个人维护

**个人知识应用 FIKRAH 的后端：笔记与语音变连接知识**

FIKRAH 个人知识移动应用的后端与 LLM 能力仓库：支持保存书面笔记与语音转录、LLM 生成标题建议与措辞润色（需用户显式接受）、基于嵌入的语义检索、带来源引用与 SSE 流式输出的 RAG 对话、概念关系图数据导出。后端采用分层模块化架构，以 Docker Compose 编排部署在 Microsoft Azure，后台工作者隔离笔记处理、邮件投递与向量维护。部署凭据与镜像分离，镜像以非 root 用户运行，并通过 GitHub Actions 完成测试与部署流水线。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语义检索加来源引用校验的 RAG 对话，支持 SSE 流式响应
- LLM 输出经 schema 校验，改写需用户显式接受
- Docker Compose 部署于 Microsoft Azure，后台工作者隔离不同负载
- 概念重叠生成笔记间图关系数据供可视化

## 适用场景

- 保存笔记与语音转录并在个人工作区整理
- 跨笔记语义搜索而非仅关键词匹配
- 基于项目知识库进行带出处的对话问答
- 发现笔记之间的概念关联并可视化

## 场景标签

`知识库管理` `RAG` `语义搜索` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L50: Retrieval-augmented generation (RAG) combines relevant notes with conversation
> L80: The backend runs on **Microsoft Azure** as Docker containers orchestrated with

## 星数曲线

```mermaid
xychart-beta
    title "theg4br/fikrah 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-10"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-11-29 3 → 2026-12-10 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `7acb5e506e31` · [字段定义](../../DATASET.md)*
