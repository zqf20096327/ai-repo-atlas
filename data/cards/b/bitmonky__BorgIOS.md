# bitmonky/BorgIOS

⭐ 63 · JavaScript · GPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/bitmonky/BorgIOS) · 个人维护

**给开发者的 P2P 自组织分布式网络操作系统，内置 AI agent 群落**

BorgIOS 是一个点对点网络操作系统：节点以相同代码克隆运行，按浅层广播树自组织，节点间通过带时间戳的 EC 签名 JSON 消息通信，身份由 24 词助记词生成的密钥对承担，数据以 SHA-256 分片存储并按副本阈值自愈复制。功能按 cell（隔离进程）划分，含分片存储、媒体流、网络时钟同步、Borg Shells 账本与交易单元。AI 层的 borgAgentCell 运行一组可读写网络记忆、自选分工、改写自身 prompt 的 agent。项目声明处于实验阶段，不适合生产使用，通过 nodeJS 客户端 borgHUI 访问。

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

- 无中央服务器/域名/CA/登录的 P2P 网络，身份即 EC 密钥对
- 数据以签名分片分布式存储，读取即健康检查，副本低于阈值自动复制
- borgAgentCell 运行多 agent 群落：自然语言记忆检索、自选分工、改写自身 prompt
- 内置 Borg Shells 账本经济，节点凭存储/算力/带宽贡献获得报酬

## 适用场景

- 在无中心化基础设施的前提下搭建分布式存储与消息网络
- 让 AI agent 以签名分片形式持久化记忆并协作阅读代码库
- 研究自组织网络拓扑与去中心化身份机制

## 场景标签

`多智能体` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L16: BorgIOS is a peer-to-peer network operating system where services are self organizing networks of identical cells.
> L91: |`borgAgentCell`|AI agent colony|
> L203: BorgIOS runs a colony of specialized AI agents that:

## 星数曲线

```mermaid
xychart-beta
    title "bitmonky/BorgIOS 星数(近 12 点)"
    x-axis ["2026-11-21", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-20"]
    y-axis "stars" 34 --> 65
    line [36, 40, 42, 48, 53, 55, 57, 59, 61, 62, 63, 63]
```

2026-11-21 36 → 2026-12-20 63（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `422cee725307` · [字段定义](../../DATASET.md)*
