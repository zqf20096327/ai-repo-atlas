# barakmich/bbqvec

⭐ 36 · Rust · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/barakmich/bbqvec) · 个人维护

**Go 与 Rust 的嵌入式向量索引库，提供近似 KNN 检索**

以 Go 与 Rust 双语言库形式提供的嵌入式向量索引，核心功能为近似 K 近邻检索。Go 与 Rust 可互相重开同一格式的索引文件，支持 none (f32) 与 float16 (f16) 两种量化；Rust 的 DiskBackend 基于 memmap2 实现磁盘索引，通过 sync/close 持久化变更。README 自述仍处早期阶段，Go 侧更成熟、Rust 侧速度更快，量化选项（如 Hamming 距离）在 TODO 列表中尚未实现，仅含 Go/Rust 代码示例，无安装包或服务端部署说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Go 与 Rust 双语言实现，索引文件跨语言互开
- 支持 f32 与 float16 量化，Rust 提供 memmap2 磁盘后端
- 通过 sync/close 将变更持久化到搜索索引

## 适用场景

- 在 Go 或 Rust 应用内嵌入向量相似度检索
- 对向量索引做 float16 量化以减小存储
- 跨进程/跨语言重开同一份索引文件

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L10: BBQvec is an open-source, embedded vector database index for Go and Rust, providing approximate K-nearest-neighbors
> L34: `DiskBackend` uses `memmap2` and can reopen the same `none` (f32) and

## 星数曲线

```mermaid
xychart-beta
    title "barakmich/bbqvec 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 35 --> 37
    line [36, 36]
```

2026-12-03 36 → 2027-01-02 36（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `767f4154a000` · [字段定义](../../DATASET.md)*
