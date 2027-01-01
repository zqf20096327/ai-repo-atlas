# reductstore/reductstore

⭐ 593 · Rust · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/reductstore/reductstore) · [官网](https://www.reduct.store) · 组织维护

**面向机器人与工业 IoT 的按时间索引的对象存储**

一个以时间为索引的对象存储系统，用于持续摄入图像、视频、传感器读数、日志、文件和 ROS bag 等二进制数据；每条记录带时间戳与标签，支持按时间范围和标签查询、基于容量的 FIFO 环形缓冲保留策略、按条件选择性向上游复制，以及压缩与删除的生命周期策略。目标用户为需要保留边缘历史数据并按操作上下文检索的机器人平台、工业 IoT 管道与边缘系统。README 明确列出不适配场景：纯数值数据、纯 blob 存储、消息队列用途。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 时间戳+标签+二进制载荷合为一条记录，支持时间与标签联合查询
- 基于容量的 FIFO 配额，将固定磁盘作为环形缓冲管理
- 按 entry 和标签条件选择性复制到另一实例
- 生命周期策略：保留、压缩、删除历史数据

## 适用场景

- 回放机器人相机帧、遥测与日志以排查事故或模型失败
- 边缘侧保存有界历史数据，仅把筛选后的数据转发到云端
- 按元数据管理数据生命周期，如保留 30 天后压缩再保留 60 天

## 场景标签

 · 领域:数据存储/机器人与工业 IoT

## 证据(README 行号)

> L24: ReductStore is high-performance, time-indexed object storage for robotics and industrial IoT.
> L62: - Edge AI systems that need retention, labeling, and historical retrieval without building a custom storage stack
> L119: 3. You need a message broker. Although ReductStore provides subscription and publishing functionality, it is desig

## 星数曲线

```mermaid
xychart-beta
    title "reductstore/reductstore 星数(近 12 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-17", "2026-12-20", "2026-12-25", "2026-12-26", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 456 --> 606
    line [468, 469, 470, 471, 473, 593, 594, 593, 592, 593, 594, 593]
```

2026-12-03 468 → 2027-01-01 593（+125）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `e61a7ef628e1` · [字段定义](../../DATASET.md)*
