# ubc-provenance/PIDSMaker

⭐ 156 · Python · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/ubc-provenance/PIDSMaker) · [官网](https://ubc-provenance.github.io/PIDSMaker/) · 组织维护

**帮科研者用神经网络构建入侵检测系统的框架**

面向主机溯源数据（PIDS）与网络事件（NIDS）的深度学习入侵检测系统构建框架：单一代码库与流水线在 17 个系统与 17 个数据集上运行实验，各系统通过 YAML 配置文件描述并可继承改造为新变体。提供 CLI 运行、W&B 实验监控、后台并行、超参调优模式，以及交互式 3D 节点嵌入查看器；数据集经 pip 安装后自动从 Hugging Face 下载并以 DuckDB 就地读取，输出可复现（固定随机种子配置）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一流水线运行 17 个已发表系统（Velox、Kairos、ThreaTrace 等）
- YAML 配置继承机制快速定制/新建检测系统变体
- 17 个数据集自动从 Hugging Face 下载，含 Parquet 预处理格式
- 超参网格调优与 --training.stable_optim 降低训练不稳定性

## 适用场景

- 复现论文中的溯源/网络入侵检测实验结果
- 在现有 PIDS 基础上改组件做新系统研究
- 在公开 APT 攻击数据集上训练并评估检测模型

## 场景标签

`科研工具` `网络安全` · 领域:学习与行业

## 证据(README 行号)

> L25: The first framework to build and experiment with deep learning intrusion detection systems, on **host provenance** 
> L26: A single codebase and pipeline runs 17 state-of-the-art systems on 17 datasets of both families, and makes them eas
> L34: pip install pidsmaker

## 星数曲线

```mermaid
xychart-beta
    title "ubc-provenance/PIDSMaker 星数(近 11 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-14", "2026-11-20", "2026-11-22", "2026-11-26", "2026-11-27", "2026-12-05"]
    y-axis "stars" 140 --> 157
    line [144, 141, 146, 147, 148, 149, 150, 151, 152, 155, 156]
```

2026-11-02 144 → 2026-12-05 156（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `61347e3dc038` · [字段定义](../../DATASET.md)*
