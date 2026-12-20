# yantrikos/yantrikdb

⭐ 86 · Rust · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/yantrikos/yantrikdb) · [官网](https://yantrikdb.com) · 个人维护

**为 AI agent 提供带时间衰减与矛盾检测的记忆引擎**

以嵌入式 Rust 库（含 Python 绑定）形式提供的管理型记忆引擎，区别于纯向量存储：支持时间衰减、自主整合、矛盾检测与知识图谱，检索基于 HNSW 向量索引加混合词法通道。默认捆绑 potion 系列嵌入模型（离线时回退内置 64 维模型，不依赖 HuggingFace 下载）。上层 yantrikdb-server 提供 HTTP 网关、MCP 服务与基于 openraft 的多节点集群。使用限制：同一进程内不得用第二个 SQLite 库打开存储文件，否则可能损坏数据。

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

- 五种索引合一：HNSW 向量、知识图谱、时间、衰减堆、KV 存储
- MCP 接入方式：pip 安装后配置到 Claude/Cursor 等 MCP 客户端即可自动记忆
- 内置基准与评测脚本（含 LongMemEval-S、与 mem0/Zep/Letta 同语料对比）
- 集群模式经 openraft 实现多节点复制与 read-your-writes

## 适用场景

- 给长期运行的 agent 添加会话间持久的记忆层
- 检测并处理记忆库中相互矛盾的事实记录
- 替代将全部历史塞入上下文窗口的文件式记忆方案
- 多节点部署下保持记忆数据一致性的服务端架构

## 场景标签

`Agent 记忆` `知识图谱` `向量数据库` · 领域:Agent 开发

## 证据(README 行号)

> L8: YantrikDB is the engine that manages memories instead of just storing them —
> L10: knowledge graph, in an embeddable Rust library with Python bindings.
> L22: ### For AI agents (MCP — works with Claude, Cursor, Windsurf, Copilot)

## 星数曲线

```mermaid
xychart-beta
    title "yantrikos/yantrikdb 星数(近 11 点)"
    x-axis ["2026-11-21", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-18", "2026-12-20"]
    y-axis "stars" 75 --> 87
    line [76, 77, 78, 79, 81, 82, 83, 84, 85, 86, 86]
```

2026-11-21 76 → 2026-12-20 86（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `0286b826ad5e` · [字段定义](../../DATASET.md)*
