# ai-robots-txt/ai.robots.txt

⭐ 4,332 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/ai-robots-txt/ai.robots.txt) · [官网](https://github.com/ai-robots-txt/ai.robots.txt/releases.atom) · 组织维护

**屏蔽 AI 训练爬虫的 robots.txt 与服务器配置清单**

维护一份用于排除 LLM 训练爬虫及 LLM 调用的 bot 的清单，仓库提供 robots.txt（实现 RFC 9309 Robots Exclusion Protocol）以及 Apache (.htaccess)、Nginx、Caddy、HAProxy、lighttpd 的拦截配置片段，站长可将其纳入自己的站点配置。不排除用于常规搜索索引的爬虫。通过 GitHub release 发布新版本，并提供 RSS/Atom 订阅更新，接受社区贡献新增 bot 条目。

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

- 提供 robots.txt 及 Apache/Nginx/Caddy/HAProxy/lighttpd 五种服务器拦截配置文件
- robots.txt 实现 Robots Exclusion Protocol（RFC 9309）
- 通过 GitHub release 发布并支持 RSS/Atom 订阅清单更新
- 接受社区贡献新增 bot 条目，并有发布流程说明

## 适用场景

- 给个人或企业网站屏蔽 AI 训练爬虫
- 在 Nginx/HAProxy 等服务器配置中直接引入拦截规则
- 订阅清单更新以跟进新增的 AI 爬虫

## 场景标签

 · 领域:网站运维/反爬虫

## 证据(README 行号)

> L5: The goal of this project is to exclude robots ("bots") used to train AI Large Language Models (LLMs) and bots invoke
> L15: This repository provides the following files in the top-level directory[^root]:
> L24: `robots.txt` implements the Robots Exclusion Protocol (RFC 9309).

## 星数曲线

```mermaid
xychart-beta
    title "ai-robots-txt/ai.robots.txt 星数(近 22 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 4273 --> 4337
    line [4278, 4279, 4283, 4289, 4292, 4295, 4298, 4300, 4306, 4308, 4309, 4313, 4316, 4318, 4317, 4319, 4320, 4322, 4326, 4325, 4329, 4332]
```

2026-12-02 4,278 → 2026-12-31 4,332（+54）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `cb593855a8ac` · [字段定义](../../DATASET.md)*
