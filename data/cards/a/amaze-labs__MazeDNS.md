# amaze-labs/MazeDNS

⭐ 33 · Go · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/amaze-labs/MazeDNS) · 组织维护

**多站点自托管 DNS 过滤解析器，控制面统一管理**

面向多站点环境的自托管 DNS 过滤解析器，由一个控制面承载配置与仪表盘，多个解析器以密钥注册、同步配置并在控制面失联时用本地副本继续应答。过滤能力包括 blocklist、自定义允许/阻止规则、整类拦截；域名分类结合本地 500 万域名类别库与可选远程 AI 模型，新域名给出 0–100 可信评分并支持人工审核或自动拦截。以两个容器分发：控制面（Web UI/API）与解析器（DNS/DoT/DoH），提供 Docker Compose 与 Kubernetes 部署路径，AGPL v3 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个控制面驱动任意数量 DNS 解析器，解析器可离线自治应答
- 域名分类：本地类别库加可选远程 AI 模型，新域名 0–100 评分
- DoT/DoH 服务器与上游、DNSSEC 透明转发、权威区域、每客户端限速
- 本地记录与条件转发，支持 split-horizon 作用域

## 适用场景

- 多站点/多网络环境集中管理 DNS 过滤策略
- 按类别（成人、赌博、社交）整网拦截并按设备查看流量构成
- 对网络中新增域名做风险评分并人工或自动处置
- 用本地记录管理内网域名与反向解析

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L6: A self-hosted **DNS filtering resolver**, like AdGuard Home or Pi-hole, built for
> L39:  common platforms, and optionally an AI model.
> L42:  the name, an optional AI model). Risky ones wait for your review or are

## 星数曲线

```mermaid
xychart-beta
    title "amaze-labs/MazeDNS 星数(近 9 点)"
    x-axis ["2026-12-04", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 17 --> 34
    line [18, 24, 26, 28, 30, 31, 32, 33, 33]
```

2026-12-04 18 → 2027-01-02 33（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `7437f1847c1e` · [字段定义](../../DATASET.md)*
