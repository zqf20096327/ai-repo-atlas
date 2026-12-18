# nostrface/nostrface

⭐ 55 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/nostrface/nostrface) · [官网](https://nostrface.co) · 个人维护

**去中心化的开源权重模型与数据集发布、发现与分发层**

基于 Nostr 的开放权重模型/数据集协调层：发布者生成签名的 NIP-35（kind 2003）事件记录磁力链接与文件哈希，实际传输通过内置引擎的 BEP-52 v1+v2 混合种子（tracker+DHT）完成，Hugging Face 修订版可作为 web seed 回退。带 CLI（nf publish/download/scrape 等，JSON 输出）、可自托管 relay、Web 客户端与 Docker autopilot 做种器；下载经 SHA-256 校验，健康度按信任名单标注 trusted/claimed。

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

- 签名 NIP-35 事件承载磁力链接、SHA-256 与元数据，无中心索引
- BEP-52 混合 v1+v2 种子 + tracker/DHT + BEP-19/flat web seed 回退
- 下载后 SHA-256 校验，篡改文件标记 tampered
- CLI 全命令输出 JSON，提供 Torznab 端点供 agent 使用

## 适用场景

- 发布本地模型目录为可验证的 P2P 种子事件
- 从 Hugging Face 导入仓库并固定到具体 commit
- 自托管 relay 并运行做种器抢救濒危模型
- 通过 agent API 或 Torznab 程序化检索模型

## 场景标签

 · 领域:AI 基础设施/模型分发

## 证据(README 行号)

> L17: A **Nostr-native, censorship-resistant discovery and coordination layer for
> L19: signed NIP-35 (kind 2003) events; actual file transfer is BitTorrent —
> L225: |§5.5 Agents|CLI with JSON output; Torznab endpoint; simple agent API|all `ow` commands print JSON; `nf torznab` s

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `6bd434b787f4` · [字段定义](../../DATASET.md)*
