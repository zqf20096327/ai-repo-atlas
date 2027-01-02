# nostrface/nostrface

⭐ 78 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/nostrface/nostrface) · [官网](https://nostrface.co) · 组织维护

**为开放权重模型与数据集提供抗审查的发现、验证与 P2P 分发层**

基于 Nostr 与 BitTorrent v1+v2 的开放权重 AI 模型/数据集归档系统：以 Schnorr 签名的 NIP-35 (kind:2003) 清单发布内容寻址的 BEP-52 混合种子，文件传输走 BitTorrent（tracker+DHT），HTTPS WebSeeds 与 IPFS 网关作后备，下载前强制逐文件 SHA-256 校验。提供 Rust/Go 零运行时单二进制 CLI（nf）、本地 Web UI 与 SQLite 中继、Docker 自动播种器、下载前权重检查（weight-xray）与浏览器端 Parquet 预览；目录 API 公开无需账号，界面支持 6 种语言与 Tor 镜像。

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

- 4,360+ 已验证归档（约 445 TB），CLI 支持 Rust/Go 单二进制零运行时
- 发布/下载均基于 NIP-35 签名清单 + BEP-52 混合种子 + SHA-256 逐文件校验
- 下载前 weight-xray 检查：NaN/Inf 损坏、VRAM 适配、架构重标等 7 项检测
- 公开无鉴权目录 API（NDJSON、Torznab、RSS）与 nf ui 一键本地中继

## 适用场景

- 搭建抗审查的模型/数据集镜像并自动播种濒危种子
- 下载大模型权重前做供应链检查（权重异常、pickle 风险）
- 用脚本或 agent 通过公开目录 API 做跨目录哈希审计
- 作为 hf 命令的替代流程拉取并播种 Hugging Face 模型

## 场景标签

 · 领域:AI 基础设施/去中心化分发

## 证据(README 行号)

> L19: A **Nostr-native, censorship-resistant discovery, verification, and P2P distribution layer for open-weight AI model
> L21: Publish and discover content-addressed **BEP-52 hybrid (v1+v2)** BitTorrent swarms via Schnorr-signed **NIP-35 (`ki
> L29: - **4,360+ Verified Archives (~445 TB) & Multi-Runtime Native CLIs:** Zero-runtime single-binary CLIs in **Rust (`n

## 星数曲线

```mermaid
xychart-beta
    title "nostrface/nostrface 星数(近 14 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 10 --> 84
    line [16, 39, 46, 55, 58, 60, 61, 63, 64, 66, 71, 74, 78, 78]
```

2026-12-14 16 → 2027-01-02 78（+62）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `64d57c5fd0d9` · [字段定义](../../DATASET.md)*
