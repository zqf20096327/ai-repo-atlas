# milvus-io/birdwatcher

⭐ 67 · Go · Apache-2.0 · 推送 2026-11-21 · [GitHub](https://github.com/milvus-io/birdwatcher) · 组织维护

**Milvus 系统的 etcd 调试与元数据巡检工具**

面向 Milvus 2.0 及以上版本的调试工具，连接 etcd 检查系统状态：查看 collection 元数据、备份 etcd 数据、提供 OSS 对象存储路径补全，并支持在快照恢复后修复 segment 索引类型记录（预览、compare-and-swap 写入、读回验证）。需 Go 1.18+ 环境，从源码克隆安装。修复命令不支持 TiKV 与离线备份，且要求操作者自行核实索引实际类型。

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

- 连接 etcd 查看 Milvus collection 元数据状态
- 备份 etcd 元数据为 gz 文件
- OSS 对象存储路径补全（可配置开关）
- 修复快照恢复后缺失/错误的 segment 索引类型记录

## 适用场景

- 排查 Milvus 集群 etcd 中的元数据问题
- 变更前备份 Milvus 的 etcd 元数据
- 快照恢复后修复 segment 索引类型字段

## 场景标签

 · 领域:数据库/运维调试工具

## 证据(README 行号)

> L5: A debug tool for Milvus 2.0 or later. This tool connects to etcd and inspects some status of the Milvus system.
> L17: git clone https://github.com/milvus-io/birdwatcher

## 星数曲线

```mermaid
xychart-beta
    title "milvus-io/birdwatcher 星数(近 2 点)"
    x-axis ["2026-10-30", "2026-12-02"]
    y-axis "stars" 66 --> 68
    line [67, 67]
```

2026-10-30 67 → 2026-12-02 67（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `c1911b0bc80a` · [字段定义](../../DATASET.md)*
