# SilasEigen/neb

⭐ 19 · Rust · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/SilasEigen/neb) · [官网](https://neuralenginebyte.org) · 个人维护

**用神经网络训练步骤做工作量证明的加密货币**

NEB (Neural Engine Byte) 是一种工作量证明加密货币，其挖矿过程即训练链上拥有的小型卷积网络：每次尝试为 16 个样本上的一次确定性整数训练步骤，梯度摘要作为票据，节点通过重放验证区块，无需零知识证明。链轮换训练两个模型，数据为 Kepler 与 TESS 系外行星搜索的公开科学数据。经济层为 UTXO/Ed25519/BLAKE3，无虚拟机，区块时间目标 60 秒，每区块 20 NEB 并每 450,000 区块减半，含 5% 项目份额。提供节点、钱包、CPU/GPU 挖矿程序与 Docker 部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每次挖矿尝试为一次确定性整数训练步骤，梯度摘要即票据
- 节点通过重放验证区块（约 0.5 ms/尝试），无零知识证明与受信方
- 训练数据为 Kepler 与 TESS 系外行星搜索公开数据集，模型发布于 Hugging Face
- 提供 Windows/Linux 二进制、Docker Compose 与 Rust 源码三种运行方式

## 适用场景

- 参与以模型训练为有用工作的挖矿
- 运行节点验证并同步该区块链
- 研究确定性整数训练与工作量证明协议的结合

## 场景标签

 · 领域:区块链/加密货币

## 证据(README 行号)

> L5: NEB (Neural Engine Byte) is a proof-of-work cryptocurrency where mining trains a neural network. Every mining attemp
> L31: NEB's innovation lies in the protocol-level integration of deterministic neural network training with proof of work

## 星数曲线

```mermaid
xychart-beta
    title "SilasEigen/neb 星数(近 11 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-17", "2026-12-18", "2026-12-25", "2026-12-26"]
    y-axis "stars" 8 --> 20
    line [9, 10, 11, 12, 14, 15, 16, 17, 18, 19, 19]
```

2026-11-27 9 → 2026-12-26 19（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `5af355e33529` · [字段定义](../../DATASET.md)*
