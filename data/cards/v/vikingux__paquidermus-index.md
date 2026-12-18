# vikingux/paquidermus-index

⭐ 3 · Go · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/vikingux/paquidermus-index) · [官网](https://vikingux.github.io/paquidermus-index/) · 个人维护 · 中文 README

**给 AI agent 提供可引用数据来源的本地精确上下文索引**

以 Go 单二进制运行的本地索引工具：将 LANDDY `.lnd` 笔记与文档索引为 SQLite（FTS5 全文检索 + 可选向量），供用户与 AI agent 查询并引用具体文本块。`resolve` 校验引用块哈希返回 ok/stale/missing，`recall` 以 RRF 融合 BM25、向量、关系图与时间四路检索并按 token 预算输出，另有 inbox 转换 PDF/HTML/邮件、Memory Defense 脱敏、Ed25519 完整性签名。通过 MCP（stdio/HTTP）接入 agent，提供 Docker 镜像 `memoria-server`（AGPL-3.0 或商业许可，其余部分 Apache-2.0）。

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

- `resolve` 校验引用块哈希，返回 ok/stale/missing 三态
- `recall` 四路 RRF 融合（BM25/向量/关系图/时间）+ token 预算
- Memory Defense 索引前脱敏，Ed25519 逐文件与块签名
- MCP 服务器（stdio 与 HTTP）按命名空间区分读写权限

## 适用场景

- 让 agent 回答时引用本地笔记的精确出处并校验
- 本地私有文档的 RAG 检索来源层
- 索引 Ecuador 法律文本等文档集并检测条款变更

## 场景标签

`知识库管理` `RAG` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L9: > **EN:** Paquidermus is exact-context memory for your AI: a source of citable data, not an answer engine. Your agen
> L36: - **MCP por stdio y por HTTP**, con tokens de lectura, escritura y admin por espacio de nombres.

## 星数曲线

```mermaid
xychart-beta
    title "vikingux/paquidermus-index 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-18"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-16 3 → 2026-12-18 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `a6c8a9583a08` · [字段定义](../../DATASET.md)*
