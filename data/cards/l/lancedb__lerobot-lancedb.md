# lancedb/lerobot-lancedb

⭐ 33 · Python · NOASSERTION · 推送 2026-12-02 · [GitHub](https://github.com/lancedb/lerobot-lancedb) · [官网](https://lancedb.github.io/lerobot-lancedb/) · 组织维护

**把 LeRobot v3 数据集转成 Lance 格式的机器人训练数据工具**

面向 LeRobot v3.0 机器人数据集的存储与加载工具链：`lerobot-lance-convert` 将数据集（本地目录或 Hub id）转换为三表 Lance 布局，`lerobot-lance-doctor` 在转换或训练前用五项只读检查审计上游数据集的隐性缺陷，`LanceDBDataset` 提供 map-style 的 PyTorch 训练加载器。支持混合训练：表格数据留在本地，视频按字节范围从对象存储远程读取；全局 shuffle 时 worker 可直接 seek 到批次样本。加载器返回与 LeRobotDataset 位一致的数据项。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三条 CLI/Python 入口：转换、数据体检、训练加载器一站式完成
- 零拷贝 External Blob v2：远程源只读 MP4 头建索引，8 帧窗口约 100 KB 传输
- doctor 五项只读检查，退出码即失败检查数，可直接进 CI
- 加载结果与 LeRobotDataset 位一致，LeRobot 0.7.0 原生也可读该布局

## 适用场景

- 把 Hub 或 S3 上的 LeRobot 数据集转成支持全局 shuffle 的训练格式
- 训练前审计公开数据集的隐性缺陷（聚合视频缺帧、孤儿行、零字节视频）
- 表格本地、视频远程的混合训练读取
- 在有限 episode 池内做 exactly-once 迭代训练

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L9: - **`lerobot-lance-convert`** - turns a LeRobot v3.0 dataset (local dir or Hub id)
> L14: - **`LanceDBDataset`** - the map-style training loader for the Lance layout, so
> L56: `select_anchors` pushes a frame predicate into Lance and returns a map-style view for PyTorch.

## 星数曲线

```mermaid
xychart-beta
    title "lancedb/lerobot-lancedb 星数(近 4 点)"
    x-axis ["2026-11-10", "2026-11-13", "2026-11-28", "2026-12-09"]
    y-axis "stars" 30 --> 34
    line [31, 32, 33, 33]
```

2026-11-10 31 → 2026-12-09 33（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `0b7d60fc1c86` · [字段定义](../../DATASET.md)*
