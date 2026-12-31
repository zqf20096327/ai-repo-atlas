# dhaupin/mycelium

⭐ 3 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/dhaupin/mycelium) · [官网](https://mycelium.creadev.org) · 个人维护

**面向开发者的本地优先向量数据库，用 E8/D4 格编码存储向量**

mycelium 将向量量化为紧凑的 E8/D4 格码并作为本地向量数据库与 KV 引擎运行：提供 put/search/count/scan 等集合 API、payload 过滤、WAL、事务、分支与备份，支持本地/分片/便携句柄。Python、Node（npm CLI）与 Rust 三端可读写同一校验和 MYCS3 快照，实现跨语言可移植。SQL 能力位于可选的 mycelium_ext 包，提供 PostgreSQL/MySQL/SQLite 方言子集。限制：紧凑通道为有损量化，解码返回量化向量而非原 float32；暂无网络分片、多写复制与托管服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 向量以可解码的 E8/D4 格码存储，每码有确定性解码器与误差预算
- 校验和 MYCS3 快照作为 Python/Node/浏览器间的可移植交换格式
- 本地/键分片/向量分片/便携句柄共用一套集合 API
- 可选 mycelium_ext 提供 PostgreSQL/MySQL/SQLite 方言 SQL 适配

## 适用场景

- 在本地存储与检索 embedding 向量，无需中间服务
- 在 Python 与 Node 之间以快照文件交换向量数据
- 对存储体积敏感的场景下用量化码压缩向量

## 场景标签

`向量数据库` `模型量化` · 领域:知识与检索

## 证据(README 行号)

> L17: **A fast, safe, local-first vector database built on geometric codes.**
> L21: mycelium stores vectors as compact, decodable E8 and D4 codes. Python writes,
> L23: between them without a service in the middle. One collection API covers local,

## 星数曲线

```mermaid
xychart-beta
    title "dhaupin/mycelium 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-31"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-28 3 → 2026-12-31 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `37bbddd330cc` · [字段定义](../../DATASET.md)*
