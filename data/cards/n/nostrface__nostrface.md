# nostrface/nostrface

⭐ 58 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/nostrface/nostrface) · [官网](https://nostrface.co) · 组织维护

**开放权重模型与数据集的去中心化发布、发现与种子分发层**

面向开放权重 AI 模型与数据集的 Nostr 原生发现与协调层：通过签名的 NIP-35（kind 2003）事件发布和发现 BitTorrent 磁力链，文件传输由内置引擎承担（BEP-52 混合 v1+v2 种子，trackers+DHT，BEP-19/flat web seed 兜底），无中心索引、无遥测。提供 CLI 与 Node 工具（每条命令输出 JSON 供 agent 使用）、可自托管 relay、Torznab 端点、Web 客户端（含 Models/Datasets 分页筛选）与 swarm 健康度机制（kind 2005 scrape 事件，按 Web-of-Trust 标记 trusted/claimed），下载经 SHA-256 校验。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- NIP-35 签名事件 + BEP-52 混合种子，无中心索引与遥测
- CLI 所有命令输出 JSON，附带 Torznab 端点与 agent API
- swarm 健康度事件（endangered/vulnerable/immortal），Web-of-Trust 信任过滤
- SHA-256 下载校验与每文件哈希标签作为信任边界

## 适用场景

- 去中心化发布本地模型/数据集并附签名哈希
- 按许可证、架构、量化等维度检索开放权重资源
- 部署常驻 seeder 参与抢救濒危模型的 swarm
- 通过 JSON CLI 或 Torznab 接入自动化 agent 流程

## 场景标签

 · 领域:AI 基础设施/去中心化分发

## 证据(README 行号)

> L17: A **Nostr-native, censorship-resistant discovery and coordination layer for
> L18: open-weight AI models**. Publish and discover verified BitTorrent magnets via
> L22: revisions) as fallback. No central indexer, no website, no telemetry — the

## 星数曲线

```mermaid
xychart-beta
    title "nostrface/nostrface 星数(近 4 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 13 --> 58
    line [16, 39, 46, 55]
```

2026-12-14 16 → 2026-12-18 55（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `e8ecc7c61be7` · [字段定义](../../DATASET.md)*
