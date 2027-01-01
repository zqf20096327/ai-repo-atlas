# ubc-provenance/PIDSMaker

⭐ 164 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/ubc-provenance/PIDSMaker) · [官网](https://ubc-provenance.github.io/PIDSMaker/) · 组织维护

**面向科研者的框架：构建与定制神经网络入侵检测系统**

基于主机溯源与网络事件的深度学习入侵检测实验框架：单一代码库与七阶段流水线运行 17 个已发表系统（PIDS/NIDS），覆盖 17 个数据集并支持复现实验。通过 YAML 配置文件与 CLI 参数可修改系统组件（嵌入维度、编码器、采样策略等）生成新变体，支持超参搜索、W&B 实验监控，并提供交互式 3D 嵌入查看器。因自监督训练的不稳定性，README 建议多次运行或调参后再评估结果。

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

- 单一代码库运行 17 个已发表 PIDS/NIDS 系统与 17 个数据集
- YAML 配置继承机制自定义已有系统或构建新变体
- 预训练编码器库（SPIDER、BERT、GNN 等）可替换节点特征化
- v5.0.0 起 pip 安装，数据集自动从 Hugging Face 下载

## 适用场景

- 在溯源/网络数据集上复现已发表入侵检测系统实验
- 修改已有系统的组件组合出新的检测变体
- 对检测模型的超参数做网格搜索调优
- 查看训练产出的节点嵌入以分析攻击图

## 场景标签

`网络安全` `模型训练` · 领域:学习与行业

## 证据(README 行号)

> L25: The first framework to build and experiment with deep learning intrusion detection systems, on **host provenance** 
> L26: A single codebase and pipeline runs 17 state-of-the-art systems on 17 datasets of both families, and makes them eas

## 星数曲线

```mermaid
xychart-beta
    title "ubc-provenance/PIDSMaker 星数(近 7 点)"
    x-axis ["2026-12-02", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-31", "2027-01-01"]
    y-axis "stars" 154 --> 165
    line [155, 156, 157, 160, 161, 164, 164]
```

2026-12-02 155 → 2027-01-01 164（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `adaa9b0ff8c7` · [字段定义](../../DATASET.md)*
