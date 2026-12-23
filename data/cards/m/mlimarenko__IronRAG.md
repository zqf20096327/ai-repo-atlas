# mlimarenko/IronRAG

⭐ 53 · Rust · MIT · 推送 2026-12-21 · [GitHub](https://github.com/mlimarenko/IronRAG) · 个人维护 · 中文 README

**自托管团队文档搜索与问答系统，带引用溯源**

基于 Rust 后端、PostgreSQL/pgvector 与 Redis 的自托管文档搜索与问答系统：上传文档后可检索原文片段，或通过 grounded_answer 生成带引用的答案；提供 Web 应用、REST API 与 MCP 接口，供团队成员和 AI 客户端调用。支持 Docker Compose 与 Kubernetes 部署（安装器提供 micro/small 等内存档位），通过连接器同步 BookStack、Confluence、YouTrack、Git 仓库，模型按任务绑定，扫描与图片处理需绑定 Vision 模型到 extract_text。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- grounded_answer 生成带引用的答案，可追溯原文片段
- MCP API 供 AI 客户端直接调用搜索与问答
- 连接器同步 BookStack/Confluence/YouTrack/Git 仓库
- Docker Compose 与 Kubernetes 两种部署路径，安装器含容量规划

## 适用场景

- 团队自托管知识库，检索内部文档并获得带出处引用的答案
- 让 AI agent 通过 MCP 接入企业文档检索
- 同步 Confluence/YouTrack 等工具内容到统一知识库
- 上传扫描件与图片并提取文本进入检索

## 场景标签

`RAG` `文档问答` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L16: MCP client. Use `grounded_answer` for an answer with citations, or search for
> L12:  MCP API
> L23: For a small installation on one host, start with Docker Compose, **4 vCPU and

## 星数曲线

```mermaid
xychart-beta
    title "mlimarenko/IronRAG 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-12-13", "2026-12-23"]
    y-axis "stars" 50 --> 54
    line [51, 52, 53, 53]
```

2026-11-24 51 → 2026-12-23 53（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `be268265e94b` · [字段定义](../../DATASET.md)*
