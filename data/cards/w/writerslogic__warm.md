# writerslogic/warm

⭐ 30 · Rust · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/writerslogic/warm) · [官网](https://docs.holographic-memory.com/) · 组织维护

**本地优先的 agent 联想记忆与向量检索库**

Rust 引擎，将文本、向量与事实存储在本地目录中，提供词干 BM25 与精确余弦的混合文档检索、图向量索引、remember/recall/forget/explain 记忆 API 以及向量符号（全息）事实存储。不发起网络调用、不发遥测。通过 npm/PyPI/crates.io 多语言绑定分发，可进程内嵌入、HTTP 服务或以 MCP server 形式供客户端使用。限制：单写多读的锁模型；基准测试仅覆盖单机条件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 记忆 API：remember、recall、forget、explain
- BM25 + 余弦混合检索与图向量索引
- 向量符号（全息）事实存储与模拟推理
- MCP server、多语言绑定与 agent 框架适配器

## 适用场景

- 为 AI agent 添加本地持久记忆
- 本地文档混合检索与向量搜索
- 通过 MCP 给编辑器/客户端挂载持久记忆

## 场景标签

`语义搜索` `向量数据库` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L21: A Rust engine that stores text, vectors and facts
> L24: vector-symbolic fact store. Use it inside your application, over HTTP, or from an MCP client. The
> L34: |npm|`warm-mcp`|MCP server launcher: persistent local memory for MCP clients|

## 星数曲线

```mermaid
xychart-beta
    title "writerslogic/warm 星数(近 4 点)"
    x-axis ["2026-11-21", "2026-11-29", "2026-12-18", "2026-12-20"]
    y-axis "stars" 27 --> 31
    line [28, 29, 30, 30]
```

2026-11-21 28 → 2026-12-20 30（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `f2ede03dc2e7` · [字段定义](../../DATASET.md)*
