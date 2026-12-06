# ubc-provenance/PIDSMaker

⭐ 156 · Python · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/ubc-provenance/PIDSMaker) · [官网](https://ubc-provenance.github.io/PIDSMaker/) · 组织维护

**给安全研究者：构建与定制神经网络入侵检测系统的框架**

基于主机溯源与网络事件的深度学习入侵检测实验框架：单一代码库与流水线在 17 个数据集上运行 17 个已发表系统（Velox、Kairos、Orthrus 等），七阶段流水线各环节经 YAML 配置参数化，可通过 CLI 参数或继承配置文件派生新变体，并支持超参数搜索、W&B 监控与可复现设置（固定随机种子）。v5.0.0 起经 pip 安装，数据集从 Hugging Face 自动下载，以 DuckDB 就地读取，无需 Docker 与 Postgres。附交互式 3D 节点嵌入查看器与预训练编码器（SPIDER、BERT 类、GNN 类）替换接口。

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

- 统一流水线运行 17 个溯源/网络入侵检测系统
- YAML 配置继承机制支持派生与自定义新系统
- 17 个数据集经 pidsmaker download 自动从 Hugging Face 下载
- 内置超参数调优模式与 W&B 实验监控

## 适用场景

- 复现已发表的深度学习入侵检测系统实验
- 在溯源图数据上定制新的检测系统变体
- 训练嵌入编码器用于节点特征化
- 教学场景演示入侵检测流水线

## 场景标签

`网络安全` `模型训练` · 领域:学习与行业

## 证据(README 行号)

> L25: The first framework to build and experiment with deep learning intrusion detection systems, on **host provenance** 
> L26: A single codebase and pipeline runs 17 state-of-the-art systems on 17 datasets of both families, and makes them eas

## 星数曲线

```mermaid
xychart-beta
    title "ubc-provenance/PIDSMaker 星数(近 11 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-14", "2026-11-20", "2026-11-22", "2026-11-26", "2026-11-27", "2026-12-05", "2026-12-06"]
    y-axis "stars" 140 --> 157
    line [141, 146, 147, 148, 149, 150, 151, 152, 155, 156, 156]
```

2026-11-06 141 → 2026-12-06 156（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `e064f24f45a9` · [字段定义](../../DATASET.md)*
