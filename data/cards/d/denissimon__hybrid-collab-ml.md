# denissimon/hybrid-collab-ml

⭐ 11 · Swift · MIT · 推送 2026-12-30 · [GitHub](https://github.com/denissimon/hybrid-collab-ml) · 个人维护

**隐私敏感领域的混合协同训练方案与端侧个性化参考实现**

提出一种替代经典联邦学习的两阶段训练架构：服务器在脱敏/加密后的数据上集中训练基础模型，转换为可更新的 Core ML 模型下发到设备，客户端通过 MLUpdateTask 在本地原始数据上做微调个性化。仓库提供客户端个性化阶段的参考实现（Core ML、protobuf 模型图重建、双层迁移学习、模型保存与云恢复），并给出闭环/单次两种生命周期模式，面向医疗、金融等隐私敏感领域。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 服务器受保护数据训练 + 端侧原始数据微调的两阶段流程
- 通过 protobuf 重建 Core ML 模型图并标记可更新层
- 基于 MLUpdateTask 的端侧反向传播个性化
- 个性化模型的保存、云端恢复与跨设备迁移

## 适用场景

- 医疗/金融场景下在不暴露原始数据的前提下做协同建模
- 移动端为单个用户个性化基础模型
- 评估联邦学习替代方案在真实设备上的落地方式

## 场景标签

`微调` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L10: This project demonstrates a practical approach and core mechanisms for **hybrid collaborative training** of machine
> L13: 1. **Client-side protection & global server training.** Raw user data remains on the client device. Before external
> L49: 2. **Client-side personalization.** Implemented in this repository using `Core ML`'s `MLUpdateTask` API, the client


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `da9ffe1e04fc` · [字段定义](../../DATASET.md)*
