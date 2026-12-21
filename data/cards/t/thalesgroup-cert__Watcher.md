# thalesgroup-cert/Watcher

⭐ 1,541 · Python · AGPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/thalesgroup-cert/Watcher) · [官网](https://thalesgroup-cert.github.io/Watcher/) · 组织维护

**给安全团队的自托管威胁情报与狩猎平台，AI 生成简报**

由 Thales Group CERT 开发的自托管平台：每 30 分钟读取 CERT 与安全情报源，跟踪新闻、漏洞（CISA KEV/EPSS）、仿冒域名、证书透明度、数据泄露与恶意网站监控，检测结果可导出至 TheHive、Cortex、MISP 并支持 Slack/邮件通知。AI 部分用于撰写周报与突发新闻，可配置 OpenAI、Anthropic、Gemini、Ollama 等任意 OpenAI 兼容端点及回退顺序。基于 Django 与 React，单进程运行（无 Celery/Redis），通过 Docker Compose 部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 30 分钟周期聚合 CERT 与安全情报源，按严重性聚类生成 AI 简报
- 仿冒域名监测（dnstwist、Certificate Transparency、子域名接管）
- 数据泄露搜索附页面截图，恶意网页版本化 diff 追踪
- 集成 TheHive/Cortex/MISP，支持 LDAP 与 OIDC 单点登录

## 适用场景

- 每天自动跟踪与本组织相关的安全新闻与漏洞动态
- 监控品牌仿冒域名与子域名接管风险
- 在 paste 站点与代码托管平台上搜索本组织泄露数据
- 将威胁指标导出到 MISP 或推送 TheHive 告警

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L28: Watcher is a self-hosted platform, built by the Thales Group CERT, that keeps an eye on the threats aimed at your o
> L87: - **AI**: OpenAI, Anthropic, Gemini, Ollama or any OpenAI-compatible endpoint, with a default and a fallback order;
> L83: Watcher's modular architecture ensures scalability, reliability, and easy integration with your existing security s

## 星数曲线

```mermaid
xychart-beta
    title "thalesgroup-cert/Watcher 星数(近 19 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 1444 --> 1549
    line [1452, 1453, 1455, 1456, 1457, 1459, 1460, 1461, 1463, 1486, 1517, 1526, 1527, 1532, 1534, 1537, 1538, 1541, 1541]
```

2026-11-22 1,452 → 2026-12-21 1,541（+89）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `4b9e1f2c8fb6` · [字段定义](../../DATASET.md)*
