# Peasac/DejaRAG

⭐ 10 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/Peasac/DejaRAG) · [官网](https://pypi.org/project/dejarag/) · 个人维护

**为已有 RAG 检索提供权限与版本安全的增量缓存复用**

以 Python 库形式提供的 RAG 检索增量缓存层：将问题编译为搜索步骤图，当查询被修改、文档版本变化或权限被撤销时，仅重跑受影响的步骤；每次复用前按用户当前权限校验，失败时拒绝。核心机制包括签名指纹、复用校验器、按 data_version 失效与作用域访问控制；提供 FastAPI 追踪服务器与 PostgreSQL 多服务器共享缓存。状态为 alpha，报告中包含负面结果与已修复的安全缺陷。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 增量检索：仅重跑输入、文档版本或权限变化的搜索步骤
- 每次复用按当前权限校验，撤销访问后立即停止复用
- 提供 LangChain 与 LlamaIndex 集成适配器
- 基准测试在 SEC 文件上减少 41% 搜索且输出与全量重跑一致

## 适用场景

- 为已有 RAG 应用接入可复用的检索缓存
- 多用户共享缓存且访问权限频繁变更的场景
- 文档更新或撤回后仍需保证回答可追溯一致的系统

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L25: Wrap the search your RAG app already does. DejaRAG sends only the queries whose results can't be
> L215: - **LLM boundary**: the model proposes an intent and cited answers. Plan edges, reuse and access

## 星数曲线

```mermaid
xychart-beta
    title "Peasac/DejaRAG 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-23"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-21 10 → 2026-12-23 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `1b5fde87d410` · [字段定义](../../DATASET.md)*
