# nostrface/nostrface

⭐ 60 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/nostrface/nostrface) · [官网](https://nostrface.co) · 个人维护

**面向开源权重模型的抗审查发布与发现层（Nostr+BitTorrent）**

基于 Nostr 与 BitTorrent 的开放权重模型/数据集发布与发现基础设施：发布方用签名的 NIP-35 kind-2003 事件公告 magnet 链接，文件经内置引擎以 BEP-52 v1+v2 混合种子点对点传输，回退到 BEP-19 或 flat web seed（可固定 Hugging Face revision）；下载按事件内 SHA-256 标签逐一校验。提供 CLI（nf publish/download/scrape 等，输出 JSON）、自动做种器、可自托管 relay 与网页客户端，支持种子健康信任模型（follow 名单区分 trusted/claimed）。无中心索引、无遥测。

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

- NIP-35 kind-2003 签名事件承载模型/数据集元数据与 magnet
- BEP-52 混合 v1+v2 种子，trackers+DHT 传输，web seed 回退
- 下载按 SHA-256 逐文件校验，失败文件不参与做种
- 种子健康 kind-2005 事件与 Web-of-Trust 信任模型

## 适用场景

- 发布本地或 Hugging Face 仓库的模型权重并生成签名公告
- 在无中心索引的网络中发现与下载开源权重模型/数据集
- 运行自动做种器救援濒危模型
- 自托管 relay 与网页客户端浏览模型/数据集目录

## 场景标签

 · 领域:AI 基础设施/模型与数据集分发

## 证据(README 行号)

> L17: A **Nostr-native, censorship-resistant discovery and coordination layer for
> L23: network is the relay set you choose. Models **and datasets** are first-class.
> L191: - `nf download <id> --revision <sha|≥7-char prefix>` picks the event for that

## 星数曲线

```mermaid
xychart-beta
    title "nostrface/nostrface 星数(近 7 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 12 --> 64
    line [16, 39, 46, 55, 58, 60, 60]
```

2026-12-14 16 → 2026-12-21 60（+44）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `ed35832914ac` · [字段定义](../../DATASET.md)*
