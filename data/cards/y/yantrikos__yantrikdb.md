# yantrikos/yantrikdb

⭐ 86 · Rust · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/yantrikos/yantrikdb) · [官网](https://yantrikdb.com) · 个人维护

**给 AI agent 提供带遗忘与矛盾检测的持久记忆引擎**

以可嵌入 Rust 库（含 Python 绑定）形式提供的 agent 记忆引擎：除存储外提供时间衰减、矛盾检测、按需整合（consolidation）、知识图谱与基于 HNSW 的近邻召回，内置五个索引（向量/图/时间/衰减堆/KV）。默认嵌入模型 potion-base-8M 首次运行下载一次，离线回退到内置 64 维模型；store 维度创建后固定，可用 reembed() 原地重嵌。另有 yantrikdb-server 提供 HTTP API、MCP server 与 openraft 集群。库内基准测试脚本可复现，官方声明写时过滤尚未实现为同步门控。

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

- 五索引架构：HNSW 向量、知识图谱、时间、衰减堆、KV
- 矛盾检测（极性与时间冲突）与按请求的自主整合
- record_text()/recall_text() 单次 pip install 即用，无需 sentence-transformers 或 ONNX
- 基准评测脚本随仓库发布，CI 门控可复现

## 适用场景

- 为 MCP 客户端（Claude/Cursor/Windsurf/Copilot）接入持久记忆
- 替代把全部记忆塞入上下文文件的方式以节省 token
- 需要记录随时间衰减与冲突标记的 agent 记忆存储

## 场景标签

`Agent 记忆` `向量数据库` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L8: YantrikDB is the engine that manages memories instead of just storing them —
> L18: Want a server instead of a library? yantrikdb-server wraps this engine with an HTTP API, a live demo, and multi-nod
> L22: ### For AI agents (MCP — works with Claude, Cursor, Windsurf, Copilot)

## 星数曲线

```mermaid
xychart-beta
    title "yantrikos/yantrikdb 星数(近 9 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-18", "2026-12-27"]
    y-axis "stars" 77 --> 87
    line [78, 79, 81, 82, 83, 84, 85, 86, 86]
```

2026-11-28 78 → 2026-12-27 86（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 low · 依据 README sha `dd11990ce825` · [字段定义](../../DATASET.md)*
