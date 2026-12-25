# Sidiora-Labs/paxeer-monorepo

⭐ 416 · TypeScript · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/Sidiora-Labs/paxeer-monorepo) · [官网](https://paxeer.network) · 组织维护

**面向支付与代码执行的分布式区块链网络 monorepo**

Sidiora Labs 开发的 Paxeer X Network：一个分布式 HyperState Machine，用于支付、代码执行与意图路由。核心为 LayerX 内核，运行在每个 paxd 节点内，交易到达即执行、分配全局序列位置并返回签名执行回执。内核上运行原生支付、现货与永续市场、Rust 程序、带委托权限的 Agent 与推理市场、EVM、跨链桥等。仓库含共识、存储、SDK（npm/PyPI/crates.io）、Docker 部署等模块，需从源码用 make 构建节点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LayerX 内核：交易即时执行并返回签名回执后再组块投票
- 支持原生支付、现货/永续市场、Rust 程序与 EVM 预编译
- 提供 npm、PyPI、crates.io 多语言 SDK 与客户端库
- 仓库含 Docker 镜像与本地容器配置目录

## 适用场景

- 运行 paxd 节点参与 Paxeer X 网络
- 通过 SDK 集成支付与链上程序开发
- 部署带委托权限的 Agent 与推理市场服务

## 场景标签

`Agent 框架` `金融量化` · 领域:Agent 开发

## 证据(README 行号)

> L3: Paxeer X Network is a distributed HyperState Machine for payments, code execution and intent routing, developed by S
> L10: - Agents with delegated authority and the pooled inference market.
> L29: |`docker/`|Docker images and local container setup.|README|

## 星数曲线

```mermaid
xychart-beta
    title "Sidiora-Labs/paxeer-monorepo 星数(近 12 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-23", "2026-12-25"]
    y-axis "stars" 414 --> 438
    line [436, 435, 425, 421, 420, 419, 418, 417, 418, 417, 416, 416]
```

2026-11-26 436 → 2026-12-25 416（-20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `ef982ed118f3` · [字段定义](../../DATASET.md)*
