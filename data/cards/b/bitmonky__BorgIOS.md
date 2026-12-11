# bitmonky/BorgIOS

⭐ 63 · JavaScript · GPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/bitmonky/BorgIOS) · 个人维护

**自组织 P2P 网络操作系统，内含 AI agent 集群与分片存储**

BorgIOS 是一个实验性点对点网络操作系统：节点运行相同代码自组织为广播树，通过 EC 签名的 JSON 消息通信，数据以 SHA-256 哈希的分片分散存储并自我复制修复，提供媒体流、时间同步、内部账本（Borg Shells）等单元。AI 层为 borgAgentCell：一组可读取代码库、将结论存为签名分片、用自然语言检索记忆并自我改写提示词的 agent。项目自述处于开发早期，不适用于生产环境，用户需通过独立的 borgHUI NodeJS 客户端接入测试网络。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 同构节点自组织广播树，无中心服务器、域名与登录体系
- 分片分布式存储，读取即健康检查，副本不足自动补齐
- borgAgentCell：agent 将发现存为签名分片并通过自然语言检索记忆
- borgHUI 本地 NodeJS 客户端代持密钥并与网络通信

## 适用场景

- 接入七节点测试网络体验 P2P 网络操作系统
- 让 AI agent 集群协作阅读并理解系统代码库
- 探索无中心化身份与内部账本的网络架构

## 场景标签

`多智能体` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L15: BorgIOS is a peer-to-peer network operating system where services are self organizing networks of identical cells.
> L90: |`borgAgentCell`|AI agent colony|
> L200: ### borgAgentCell — The Mnemosyne Protocol

## 星数曲线

```mermaid
xychart-beta
    title "bitmonky/BorgIOS 星数(近 12 点)"
    x-axis ["2026-11-12", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 34 --> 65
    line [36, 40, 42, 48, 53, 55, 57, 59, 61, 62, 63, 63]
```

2026-11-12 36 → 2026-12-11 63（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `031589222243` · [字段定义](../../DATASET.md)*
