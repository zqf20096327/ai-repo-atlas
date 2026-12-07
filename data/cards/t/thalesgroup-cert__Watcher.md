# thalesgroup-cert/Watcher

⭐ 1,463 · Python · AGPL-3.0 · 推送 2026-12-04 · [GitHub](https://github.com/thalesgroup-cert/Watcher) · [官网](https://thalesgroup-cert.github.io/Watcher/) · 组织维护

**AI 驱动的网络威胁情报与狩猎平台**

基于 Django 与 React 的威胁情报平台，用于发现和监测新兴网络安全威胁。功能覆盖：LLM 驱动的威胁情报分析（支持多种 LLM 提供商，含默认 AI、回退机制与本地模型）、CVE 与勒索软件情报聚合（cve.circl.lu、ransomware.live）、CERT 公告 RSS 趋势监测、合法域名管理、信息泄露监控（Pastebin、GitHub 等）、恶意域名监控（TLSH 模糊哈希）与可疑域名检测（dnstwist、certstream）。支持 Docker 部署，集成 TheHive 与 MISP。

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

- LLM 驱动的威胁情报摘要，支持多提供商回退与本地模型（Qwen2.5-0.5B via llama.cpp）
- CVE/勒索软件情报：CISA KEV 在野利用标记与 EPSS 评分
- 证书透明度监控（certstream）与 DGA 域名检测（dnstwist）
- TheHive 全量同步与 MISP IOC 导出集成

## 适用场景

- 监测针对组织的可疑/仿冒域名
- 聚合多 CERT 来源的威胁趋势并生成周报
- 监控代码托管与 Pastebin 上的凭据/API key 泄露
- 将 IOC 导出至 MISP 或同步至 TheHive

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L31: Watcher is a Django & React JS platform designed to discover and monitor emerging cybersecurity threats with **AI-p
> L39: - **AI-Driven Threat Intelligence** - Transform raw threat data into actionable intelligence with the LLM of your c
> L76: - **llama.cpp** - Runs the small local model (Qwen2.5-0.5B) in its own container, used when no LLM provider answers

## 星数曲线

```mermaid
xychart-beta
    title "thalesgroup-cert/Watcher 星数(近 19 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07"]
    y-axis "stars" 1432 --> 1465
    line [1434, 1445, 1447, 1449, 1450, 1451, 1452, 1450, 1451, 1452, 1453, 1455, 1456, 1457, 1459, 1460, 1461, 1463, 1463]
```

2026-11-07 1,434 → 2026-12-07 1,463（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `9bffd6189cf7` · [字段定义](../../DATASET.md)*
