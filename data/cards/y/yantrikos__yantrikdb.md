# yantrikos/yantrikdb

⭐ 87 · Rust · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/yantrikos/yantrikdb) · [官网](https://yantrikdb.com) · 个人维护

**AI agent 的持久化记忆引擎：衰减、矛盾检测、图召回**

以嵌入式 Rust 库（带 Python 绑定）形式提供的记忆引擎，功能包括时间衰减、矛盾检测、自主整合（consolidation）、知识图谱与 HNSW 向量召回，存储为单文件（内嵌 SQLite）。通过 pip 提供 yantrikdb 库与 yantrikdb-mcp 服务器，可接入 MCP 客户端；另有 yantrikdb-server 提供 HTTP API 与 openraft 多节点部署。默认嵌入模型 potion-base-8M 首次运行下载约 28 MB，离线时回退到内置 64 维模型；附基准测试脚本（选择性召回、LongMemEval-S、与 mem0/Zep/Letta 对比）均可复现。限制：矛盾检测只覆盖结构化/识别出的单值声明，写时过滤尚未实现为同步门控。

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

- 五索引架构：HNSW 向量、知识图谱、时间、衰减堆、KV 存储
- record/recall 开箱即用，无需 sentence-transformers 或 ONNX
- pip install yantrikdb-mcp 接入 MCP 客户端，自动召回与矛盾检测
- 基准测试脚本随 CI 门控发布，含与 mem0/Zep/Letta 同语料对比

## 适用场景

- 为 agent 添加跨会话持久记忆，避免每轮从零开始
- 自动发现并记录记忆中的矛盾事实供人工复核
- 用图扩展提升实体关联型记忆的召回
- 用 yantrikdb-server 以 REST 方式部署多节点记忆服务

## 场景标签

`Agent 记忆` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L8: YantrikDB is the engine that manages memories instead of just storing them —
> L22: ### For AI agents (MCP — works with Claude, Cursor, Windsurf, Copilot)
> L18: Want a server instead of a library? yantrikdb-server wraps this engine with an HTTP API, a live demo, and multi-nod

## 星数曲线

```mermaid
xychart-beta
    title "yantrikos/yantrikdb 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-18", "2026-12-28", "2027-01-02"]
    y-axis "stars" 81 --> 88
    line [82, 83, 84, 85, 86, 87, 87]
```

2026-12-04 82 → 2027-01-02 87（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `73a9115e94fe` · [字段定义](../../DATASET.md)*
