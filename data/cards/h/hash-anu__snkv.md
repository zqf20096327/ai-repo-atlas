# hash-anu/snkv

⭐ 80 · C · Apache-2.0 · 推送 2026-11-25 · [GitHub](https://github.com/hash-anu/snkv) · [官网](https://hash-anu.github.io/snkv/) · 个人维护

**C 语言嵌入式 ACID 键值存储，支持 TTL 与向量检索**

用 C 编写的轻量嵌入式键值存储，直接操作 SQLite 的 B-tree 引擎，跳过 SQL 解析与查询计划层。提供 ACID 事务、WAL 模式、按 key 的 TTL 过期、XChaCha20-Poly1305 加密（Argon2id 派生密钥）、列族与迭代器；可选通过 usearch 构建 HNSW 向量索引存入同一 .db 文件。单头文件集成，配有断电故障注入测试与 SQLite/LMDB/RocksDB 基准数据，Apache 2.0 许可，另有付费商业支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ACID 事务 + WAL 模式 + 每 key 原生 TTL
- 按值 XChaCha20-Poly1305 加密（Argon2id 密钥派生）
- 可选 usearch HNSW 向量索引，存于同一 .db 文件
- 断电故障注入测试覆盖每次写入与同步点

## 适用场景

- 嵌入式或内存受限设备中的本地数据存储
- 需要原生 TTL 的会话、缓存与租约管理
- 在同一存储文件内做点查与向量检索

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L12: **SNKV** is a lightweight, ACID-compliant embedded key-value store written in C. It talks directly to SQLite's B-tr
> L42: - **Vector search**: HNSW index via usearch (`make vector`), stored in the same `.db` file. See examples/vector.c.

## 星数曲线

```mermaid
xychart-beta
    title "hash-anu/snkv 星数(近 5 点)"
    x-axis ["2026-10-26", "2026-10-30", "2026-11-08", "2026-11-10", "2026-11-29"]
    y-axis "stars" 77 --> 81
    line [79, 78, 79, 80, 80]
```

2026-10-26 79 → 2026-11-29 80（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `c8aab6dcb1b6` · [字段定义](../../DATASET.md)*
