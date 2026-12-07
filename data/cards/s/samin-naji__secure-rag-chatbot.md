# samin-naji/secure-rag-chatbot

⭐ 4 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/samin-naji/secure-rag-chatbot) · 个人维护

**带权限控制与审计日志的安全 RAG 问答 API**

基于 FastAPI、PostgreSQL/pgvector、本地 sentence embeddings 与 GapGPT 构建的检索增强生成 API，演示如何在 LLM 应用中加入认证、文档级授权、隐私控制与审计日志。核心机制：文档读取权限在检索查询内过滤、PII 掩码（输入/上下文/输出三层）、防御性提示与字符级上下文限制、登录/文档访问/聊天等操作的审计记录。提供 JWT + RBAC + Argon2 的用户管理与 Swagger UI。README 明确说明核心流程经手动测试，非生产安全认证；定位为本地开发与学习用途。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 文档级读取权限在检索查询内强制执行，未授权文档内容不外发
- PII 掩码覆盖邮箱、电话、US SSN 模式，含输入/上下文/输出多层
- PDF/TXT 摄入、分块、本地嵌入（all-MiniLM-L6-v2）与 pgvector 语义检索
- 登录、文档访问、上传、聊天、RBAC 拒绝事件的审计日志

## 适用场景

- 搭建带权限隔离的内部文档问答 API
- 学习 RAG 系统中的认证、授权与审计实践
- 在检索答案前对输入做 PII 掩码处理

## 场景标签

`RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L3: A security-focused **Retrieval-Augmented Generation (RAG)** API built with FastAPI, PostgreSQL, pgvector, local sent
> L14: - **Secure RAG answers** generated through the GapGPT API.

## 星数曲线

```mermaid
xychart-beta
    title "samin-naji/secure-rag-chatbot 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-07"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-11-30 3 → 2026-12-07 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `177c8f68792e` · [字段定义](../../DATASET.md)*
