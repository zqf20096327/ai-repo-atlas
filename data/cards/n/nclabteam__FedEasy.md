# nclabteam/FedEasy

⭐ 13 · Python · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/nclabteam/FedEasy) · [官网](https://fedeasy.readthedocs.io/) · 组织维护

**面向研究者与开发者的联邦学习实验框架**

基于 Flower 与 PyTorch 构建的联邦学习框架，通过 YAML 配置文件定义实验：支持 iid/dirichlet_niid 数据分布、6 个内置数据集、17 种模型架构与 15 种联邦策略（FedAvg、FedProx、FedCSGA 等），可在单机上以 Flower 仿真模式扩展到数百个客户端，训练输出保存至 out 目录。代码在 Ubuntu 上编写并测试，Windows 用户可能需调整步骤。论文发表于 SoftwareX 期刊（Elsevier）。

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

- YAML 配置驱动的联邦学习实验，划分 common/server/client 三段
- 内置 15 种联邦聚合策略与 17 种模型架构
- Flower 仿真模式可在单机运行数百客户端
- 经同行评审发表于 SoftwareX 期刊

## 适用场景

- 快速搭建并运行联邦学习对比实验
- 在教学或研究中复现多种联邦聚合策略
- 单机模拟大规模客户端参与训练

## 场景标签

`模型训练` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L5: FedEasy is an intuitive, powerful yet simple to use Federated Learning framework built on top of Flower and PyTorch 
> L61: 9. To scale clients to a few hundred, we can run Flower in simulation mode on a single machine like this:
> L97: - `strategy` : This field specifies the strategy used for Federated Learning. Currently supported strategies are [`

## 星数曲线

```mermaid
xychart-beta
    title "nclabteam/FedEasy 星数(近 2 点)"
    x-axis ["2026-12-02", "2027-01-01"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-02 13 → 2027-01-01 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `358308b11661` · [字段定义](../../DATASET.md)*
