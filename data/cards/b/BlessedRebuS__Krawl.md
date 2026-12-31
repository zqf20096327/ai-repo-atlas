# BlessedRebuS/Krawl

⭐ 863 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/BlessedRebuS/Krawl) · [官网](https://demo.krawlme.com/das_dashboard) · 个人维护

**云原生 Web 蜜罐与反爬欺骗服务器，诱捕攻击者与爬虫**

Krawl 是一个可定制的云原生欺骗服务器：生成含假管理面板、假配置文件、假凭据的仿真 Web 应用，用于检测、延迟并分析恶意攻击者、爬虫与自动化扫描器。机制包括 AI 生成的欺骗页面、无限链接蜘蛛陷阱、robots.txt 蜜罐路径、Canary Token 告警、3100+ 条 YARA 攻击检测规则（覆盖 2500+ CVE）及实时仪表盘。支持 Standalone（SQLite）与 Scalable（PostgreSQL+Redis）两种部署模式，IP 信誉系统可导出封禁清单对接防火墙。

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
- 3100+ 内置 YARA 规则检测 Web 攻击与 2500+ CVE 利用请求
- IP 信誉分类（attacker/bad_crawler/good_crawler/regular_user）与封禁清单联邦共享
- Helm Chart 原生部署 Kubernetes，可水平扩展

## 适用场景

- 给已有服务加反向代理前置蜜罐，屏蔽爬虫与恶意访问
- 收集攻击者 IP 并导出至 OPNsense、Fail2Ban、Cloudflare 等防火墙
- 在仪表盘中分析攻击载荷、凭据捕获与攻击类型分布

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L42: **Krawl** is a cloud‑native deception server designed to detect, delay, and analyze malicious attackers, web crawle
> L52: - **AI Generated Deception Pages**: **Let attackers help generate your fake vulnerable attack surface**
> L119: **Scalable**: designed for production environments or high-traffic honeypots. The Helm chart defaults to this mode

## 星数曲线

```mermaid
xychart-beta
    title "BlessedRebuS/Krawl 星数(近 17 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-17", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 843 --> 864
    line [844, 846, 847, 848, 849, 852, 856, 857, 858, 857, 859, 860, 861, 862, 863, 862, 863]
```

2026-12-02 844 → 2026-12-31 863（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `f8247030ffe0` · [字段定义](../../DATASET.md)*
