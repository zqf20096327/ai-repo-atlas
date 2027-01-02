# nostrface/nostrface

⭐ 79 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/nostrface/nostrface) · [官网](https://nostrface.co) · 组织维护

**开源权重模型与数据集的去中心化发现、校验与 P2P 分发层**

面向开源权重 AI 模型、数据集与静态 Spaces 的 Nostr 原生分发层：通过 Schnorr 签名的 NIP-35 清单发布内容寻址的 BEP-52 混合 BitTorrent 种子，下载前执行逐文件 SHA-256 校验。提供 Rust/Go 零依赖单二进制 CLI（nf）、本地 Web UI、内嵌 SQLite 中继、权重文件预下载体检（weight-xray）与浏览器端 Parquet 预览。提供 docker 种子容器与源码构建路径，无中心账户与 KYC。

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

- NIP-35 签名清单 + BEP-52 v1+v2 混合种子的发布与发现
- 逐文件 SHA-256 校验作为下载信任边界
- weight-xray 预下载权重体检（7 项检查、2300+ 检查点）
- 零下载浏览器端 Parquet 数据集预览（520+ 数据集）

## 适用场景

- 备份和抢救种子数不足的开源模型权重
- 下载大模型前先检查权重文件是否损坏
- 通过公开 API 把目录接入自己的脚本或自动化播种

## 场景标签

 · 领域:模型分发基础设施/去中心化存储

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `dcc06732fa1e` · [字段定义](../../DATASET.md)*
