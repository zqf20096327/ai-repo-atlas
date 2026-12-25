# ai-robots-txt/ai.robots.txt

⭐ 4,326 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/ai-robots-txt/ai.robots.txt) · [官网](https://github.com/ai-robots-txt/ai.robots.txt/releases.atom) · 组织维护

**给网站管理员提供封禁 AI 爬虫的清单与服务器配置**

收录各类 AI 相关爬虫的清单仓库，提供 robots.txt 以及 Apache (.htaccess)、Nginx、Caddy、HAProxy、lighttpd 五种 Web 服务器的拦截配置文件，站点管理员可直接部署以阻止列表中的 AI 爬虫访问。清单遵循 Robots Exclusion Protocol (RFC 9309)，通过 GitHub release 发版并支持 RSS/Atom 订阅更新；另收录 Traefik 插件、检测工具等第三方相关资源。许可部分提及通过 RSL 向 AI 公司授权内容的做法。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 robots.txt 及 Nginx/Apache/Caddy/HAProxy/lighttpd 拦截配置文件
- robots.txt 实现 Robots Exclusion Protocol (RFC 9309)
- 通过 GitHub release 发版并支持 RSS/Atom 订阅更新
- 收录 Traefik 插件、AI 爬虫检测工具等第三方资源

## 适用场景

- 为网站部署配置阻止 AI 爬虫抓取内容
- 阻止爬虫数据被用于 AI 模型训练
- 跟踪清单更新以应对新增 AI 爬虫

## 场景标签

 · 领域:Web运维/隐私保护

## 证据(README 行号)

> L5: This list contains AI-related crawlers of all types, regardless of purpose. We encourage you to contribute to and im
> L13: This repository provides the following files in the top-level directory[^root]:
> L22: `robots.txt` implements the Robots Exclusion Protocol (RFC 9309).

## 星数曲线

```mermaid
xychart-beta
    title "ai-robots-txt/ai.robots.txt 星数(近 23 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 4264 --> 4331
    line [4269, 4272, 4270, 4274, 4278, 4279, 4283, 4289, 4292, 4295, 4298, 4300, 4306, 4308, 4309, 4313, 4316, 4318, 4317, 4319, 4320, 4322, 4326]
```

2026-11-26 4,269 → 2026-12-25 4,326（+57）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-23 · 置信度 high · 依据 README sha `c82d1b7da0d0` · [字段定义](../../DATASET.md)*
