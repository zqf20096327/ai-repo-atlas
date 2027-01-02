# ai-robots-txt/ai.robots.txt

⭐ 4,334 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/ai-robots-txt/ai.robots.txt) · [官网](https://github.com/ai-robots-txt/ai.robots.txt/releases.atom) · 组织维护

**用于站点屏蔽 AI 训练爬虫的 robots 与服务器配置清单**

维护一份用于排除 LLM 训练爬虫及 LLM 调用 bot 的清单，不排除常规搜索引擎索引爬虫。仓库在顶层目录提供 robots.txt 以及 Apache (.htaccess)、Nginx、Caddy、HAProxy、lighttpd 五种服务器配置片段，站点管理员可直接 include 到自有配置中以拦截清单内 AI 爬虫；robots.txt 遵循 RFC 9309。另有 Traefik 插件等关联项目，清单通过 GitHub Releases 更新并支持 RSS/Atom 订阅。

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

- 提供 robots.txt 及 Nginx/Caddy/HAProxy/lighttpd/Apache 五种服务器拦截配置
- robots.txt 实现 Robots Exclusion Protocol（RFC 9309）
- 清单经 GitHub Releases 发布版本，支持 RSS/Atom 订阅更新
- 配套 FAQ 与各爬虫说明信息

## 适用场景

- 给自己的网站配置屏蔽 AI 训练爬虫
- 在 Nginx/HAProxy 等服务器配置中直接引入拦截规则
- 通过 RSS 订阅跟踪清单新增的 AI bot

## 场景标签

 · 领域:网站运维/隐私保护

## 证据(README 行号)

> L5: The goal of this project is to exclude robots ("bots") used to train AI Large Language Models (LLMs) and bots invoke
> L15: This repository provides the following files in the top-level directory[^root]:

## 星数曲线

```mermaid
xychart-beta
    title "ai-robots-txt/ai.robots.txt 星数(近 22 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 4278 --> 4339
    line [4283, 4289, 4292, 4295, 4298, 4300, 4306, 4308, 4309, 4313, 4316, 4318, 4317, 4319, 4320, 4322, 4326, 4325, 4329, 4332, 4334, 4334]
```

2026-12-04 4,283 → 2027-01-02 4,334（+51）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `ec635a195942` · [字段定义](../../DATASET.md)*
