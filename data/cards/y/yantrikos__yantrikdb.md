# yantrikos/yantrikdb

⭐ 85 · Rust · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/yantrikos/yantrikdb) · [官网](https://yantrikdb.com) · 个人维护

**为 AI agent 管理持久记忆的嵌入式 Rust 引擎**

以嵌入式库形式（单文件存储，类似 SQLite）为 AI agent 提供记忆管理：时间衰减、矛盾检测、自主整合、知识图谱与 HNSW 向量检索五个索引组合在一个引擎内。提供 Python 绑定与 Rust crate 两种接入方式，捆绑 potion-base-2M 嵌入模型实现零下载启动，亦可选用更大的 potion 系列或 sentence-transformers 模型。内置可复现的基准评测脚本与 CI 回归门控，并用 LongMemEval-S 发布完整检索曲线。yantrikdb-server 仓库在其上提供 HTTP API、MCP server 与 openraft 集群模式。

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

- 五合一索引：HNSW 向量、知识图谱、时间索引、衰减堆、KV 存储
- MCP 接入 Claude/Cursor/Windsurf/Copilot，pip install yantrikdb-mcp 即用
- 捆绑 potion-base-2M（64 维）实现离线零下载，默认 256 维模型首次运行下载一次
- 基准脚本随库发布且受 CI 门控，可单命令复现

## 适用场景

- 给每次会话都从零开始的 agent 加持久记忆层
- 在大量近似重复记忆中检索并自动发现矛盾事实
- 替代把全部记忆塞进 context 的文件式记忆方案
- 需要多节点部署时通过 yantrikdb-server 做集群复制

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L8: YantrikDB is the engine that manages memories instead of just storing them —
> L10: knowledge graph, in an embeddable Rust library with Python bindings.
> L22: ### For AI agents (MCP — works with Claude, Cursor, Windsurf, Copilot)

## 星数曲线

```mermaid
xychart-beta
    title "yantrikos/yantrikdb 星数(近 12 点)"
    x-axis ["2026-11-13", "2026-11-19", "2026-11-21", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 72 --> 86
    line [73, 75, 76, 77, 78, 79, 81, 82, 83, 84, 85, 85]
```

2026-11-13 73 → 2026-12-12 85（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `ecbaf19fdbbc` · [字段定义](../../DATASET.md)*
