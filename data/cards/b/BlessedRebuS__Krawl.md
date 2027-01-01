# BlessedRebuS/Krawl

⭐ 863 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/BlessedRebuS/Krawl) · [官网](https://demo.krawlme.com/das_dashboard) · 个人维护

**面向蓝队的云原生 Web 蜜罐服务器，诱捕分析爬虫与攻击者**

Krawl 是一个云原生欺骗服务器，通过生成含假登录页、假凭据、蜜罐路径与蜘蛛陷阱的假 Web 应用来检测、延迟并分析恶意攻击者、爬虫与扫描器。AI 用于生成欺骗页面模板。检测基于 3,100 余条内置 YARA 规则（覆盖 2,500+ CVE），每次请求被扫描并返回对应假回复。仪表盘支持活动地图、攻击分类、TLSH 威胁聚类与 IP 画像；IP 信誉评分驱动封禁列表导出与防火墙联动。部署支持 Docker 单容器、Compose 及 Kubernetes/Helm，Standalone 模式无外部依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 生成欺骗页面，可导出/导入管理
- YARA 规则检测：3,100+ 规则覆盖 2,500+ CVE 并映射 MITRE ATT&CK
- IP 信誉评分（5 信号加权）驱动封禁导出，支持 iptables/nftables/Cloudflare 同步
- 多种部署模式：Standalone（SQLite，零外部依赖）与 Scalable（PostgreSQL+Redis）

## 适用场景

- 在真实服务前部署蜜罐，识别并延迟恶意爬虫与扫描器
- 导出攻击者 IP 封禁列表，接入防火墙自动封锁
- 通过仪表盘对可疑 IP 做取证分析
- 与社区共享每周更新的攻击者封禁列表

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L8:  A modern, customizable web honeypot server designed to detect and track malicious activity from attackers and web c
> L42: **Krawl** is a cloud‑native deception server designed to detect, delay, and analyze malicious attackers, web crawle
> L52: - **AI Generated Deception Pages**: **Let attackers help generate your fake vulnerable attack surface**

## 星数曲线

```mermaid
xychart-beta
    title "BlessedRebuS/Krawl 星数(近 17 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-17", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 845 --> 864
    line [846, 847, 848, 849, 852, 856, 857, 858, 857, 859, 860, 861, 862, 863, 862, 863, 863]
```

2026-12-03 846 → 2027-01-01 863（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `20fe46dc3a34` · [字段定义](../../DATASET.md)*
