# zd87pl/loci-db

⭐ 10 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/zd87pl/loci-db) · [官网](https://wherebase.io) · 个人维护

**为机器人与 Physical AI 提供 4D 空间记忆库与新颖性检测**

以 Python 库（PyPI 包 loci-stdb，Rust 核心可选加速）形式提供 4D (x,y,z,t) 向量记忆：将嵌入按空间与时间索引，单次查询组合相似度、位置与时间窗，输出校准的新颖性分数、轨迹与因果上下文。默认进程内运行，无需服务器/Docker/GPU，可选用 Qdrant 做持久化；提供 MCP server、ROS 2 / Isaac Lab / LeRobot 示例、ESP32-P4 挂件原型与 LOCUS 机载协处理器固件，及 fleet 场景下的 LoRA 增量同步机制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 4D (x,y,z,t) 一次性索引：相似度+空间范围+时间窗的单次 query
- 校准新颖性分数 predict_and_retrieve 与轨迹/因果上下文查询
- 可选 vision extras（DINOv2/SigLIP/OpenCLIP、ONNX Runtime）支持原始 RGB 帧进出
- 提供 MCP server 与 ROS 2 / Isaac Lab / LeRobot / Rerun / MCAP 集成示例

## 适用场景

- 机器人记住物体上次出现的位置并直接走向取物
- 无人机判断场景相比上次观测是否有新变化
- 车队多机器人共享站点记忆，避免重新巡扫

## 场景标签

`Agent 记忆` `向量数据库` · 领域:Agent 开发

## 证据(README 行号)

> L3: LOCI (loci-stdb) gives robots and physical AI a 4D `(x, y, z, t)` memory of *what* they saw, *where* and *when*, so 
> L182: 1. **A library.** `pip install loci-stdb` gives any embedding an address in space and time, with one query that co

## 星数曲线

```mermaid
xychart-beta
    title "zd87pl/loci-db 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2027-01-01 10 → 2027-01-02 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `6950441da0e9` · [字段定义](../../DATASET.md)*
