# 508-dev/lightcone-forest

⭐ 4 · TypeScript · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/508-dev/lightcone-forest) · 组织维护

**自托管信息过滤器：从你选的来源每日生成一份有限、可审查的版面**

自托管的个性化信息过滤器：聚合 RSS、newsletter、Hacker News、Bluesky、Mastodon 及 Reddit 帖子，将内容分组为故事，按用户可查看的规则打分排序，每天输出一份带字数预算的版面；版面记录被过滤条目及原因，用户反馈可训练过滤器。运行需 Docker Compose，模型经 OpenAI 兼容 API 接入，支持托管或本地模型。提供托管服务所需功能：注册邀请、配额、邮件版面、计费等。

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

- 每日一份有限版面，含字数预算与被过滤条目及原因
- 评分规则可查看，Like/Less like 反馈调整过滤器
- 支持托管或本地模型（OpenAI 兼容 API）
- 投票、兴趣、静音导出为可移植过滤器文件

## 适用场景

- 自托管个人新闻聚合器，控制每日阅读量
- 聚合 newsletter 与社交时间线并自动分组故事
- 用本地模型运行私有信息过滤服务

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: An information filter for the age of LLM slop. It collects what you choose to read
> L13: - **Yours:** runs on your machine with the models you choose, hosted or local. Your votes,

## 星数曲线

```mermaid
xychart-beta
    title "508-dev/lightcone-forest 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2027-01-01 4 → 2027-01-02 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `486ad616daa8` · [字段定义](../../DATASET.md)*
