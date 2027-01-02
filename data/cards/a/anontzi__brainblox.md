# anontzi/brainblox

⭐ 3 · JavaScript · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/anontzi/brainblox) · [官网](https://brainblox.world) · 个人维护

**把 AI 模型逐字节存上 Solana 并可在浏览器/终端离线对话的游戏**

Brainblox 将 GGUF 模型切成 130,010 个片段上传至 Solana Edgenet，每个片段以 ML-DSA-44 后量子签名在链上验证。游戏把模型字节映射为方块世界，聊天模型在本地运行、可断网使用。自带从零训练的 10.4M 参数模型 Q404 Spark（20 MB）供浏览器版使用，Qwen3.5-0.8B 与 SmolLM2-135M 从终端运行；另提供 Minecraft Java 地图与 Fabric mod、PWA 形式的 Bunker 兑换页与 $BBLX 代币统计。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型逐字节上链，每片段附 ML-DSA-44 后量子签名并在链上验证
- Q404 Spark 自研 10.4M 参数模型，浏览器本地离线运行
- 提供 Minecraft Java 1.21.4 地图与 Fabric mod（/tx 查询、/ask 对话）
- Bunker 页面为 PWA，支持离线签名 SOL/USDC 兑换订单

## 适用场景

- 在浏览器或终端离线与链上存储的模型对话
- 在 Minecraft 中查看方块对应的链上交易并向 AI 提问
- 跟踪模型上传 Solana 的进度与交易记录

## 场景标签

 · 领域:游戏/区块链实验

## 证据(README 行号)

> L14: What if every block had a brain cell? In Brainblox it does: every block is one byte of a real AI, stored on Solana 
> L25: world where one block is one byte. The chat model runs on your own computer.

## 星数曲线

```mermaid
xychart-beta
    title "anontzi/brainblox 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `7dde3fda4b6b` · [字段定义](../../DATASET.md)*
