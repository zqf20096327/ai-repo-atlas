# BlessedRebuS/Krawl

⭐ 863 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/BlessedRebuS/Krawl) · [官网](https://demo.krawlme.com/das_dashboard) · 个人维护

**给安全团队提供 Web 蜜罐与反爬诱捕的云原生欺骗服务器**

Krawl 是一个云原生 Web 欺骗服务器（honeypot），通过生成带低悬漏洞的假 Web 应用（假后台、假配置文件、假凭据、canary token）来检测、延迟并分析恶意攻击者、爬虫与自动化扫描器。内置 YARA 检测规则（3,100+ 条规则、覆盖 2,500+ CVE）、spider trap、实时仪表盘（攻击地图、TLSH 聚类的威胁活动、IP 溯源画像）与 IP 信誉评分；支持输出 banlist 并同步到防火墙/WAF。部署支持 Standalone（SQLite）与 Scalable（PostgreSQL+Redis）两种模式，提供 Docker、Docker Compose、Helm/Kubernetes 与 Python/uvicorn 多种运行方式。AI 能力为生成欺骗页面模板。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 生成欺骗页面，可导出/导入管理
- YARA 攻击检测：3,100+ 内置规则覆盖 2,500+ CVE，并返回对应的假响应
- 实时仪表盘：IP 地图、TLSH 模糊哈希威胁聚类、IP 信誉画像
- banlist 联邦共享与 Cloudflare WAF/防火墙导出集成

## 适用场景

- 在反向代理旁挂一个蜜罐来掩护真实服务、诱捕恶意扫描
- 自动封禁攻击者 IP 并导出到 iptables/Fail2Ban/Cloudflare
- 分析针对 Web 服务的攻击载荷与来源 IP 信誉
- 消耗爬虫与扫描器资源以区分恶意流量

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L8:  A modern, customizable web honeypot server designed to detect and track malicious activity from attackers and web c
> L52: - **AI Generated Deception Pages**: **Let attackers help generate your fake vulnerable attack surface**
> L274: ## AI-Generated Deception Pages

## 星数曲线

```mermaid
xychart-beta
    title "BlessedRebuS/Krawl 星数(近 17 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-17", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 839 --> 865
    line [843, 841, 844, 846, 847, 848, 849, 852, 856, 857, 858, 857, 859, 860, 861, 862, 863]
```

2026-11-28 843 → 2026-12-27 863（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `454a41b30362` · [字段定义](../../DATASET.md)*
