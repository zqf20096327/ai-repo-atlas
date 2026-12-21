# madhanio/followme

⭐ 22 · TypeScript · MIT · 推送 2026-10-29 · [GitHub](https://github.com/madhanio/followme) · [官网](https://followme-landing.vercel.app) · 个人维护

**开发者自动化 GitHub 仓库发现、LLM 评估与互关管理工具**

FollowMe 持续搜索用户新建的技术栈仓库，用 NVIDIA NIM 与 Groq 的 LLM 对代码片段和 README 打 1–10 分，筛选活跃的同侪开发者账号，自动 star 高分项目并按可配置宽限期（默认 7 天）管理互相关注与自动取关。内建 GitHub API 配额监控、评分缓存防重复评估、每日动作上限与随机间隔等防滥用机制。部署方式为 Docker Compose 本地运行，或 Render（Worker）+ Vercel（Dashboard）+ Supabase 云端自托管，并可通过 GitHub Actions 每 6 小时定时触发。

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

- NVIDIA NIM 与 Groq LLM 对仓库打 1–10 分，容错解析 JSON 输出
- Supabase 持久化低分/跳过仓库缓存以节省 LLM API 额度
- GitHub Core/Search API 实时配额监控与 <20% 自动暂停
- 支持主密码与 GitHub OAuth 双登录方式

## 适用场景

- 自动发现并评估我技术栈里的新仓库
- 按账号成熟度和关注比例筛选值得关注的同侪开发者
- 本地或云端自托管一套带仪表盘的关注管理服务

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L4: Automated GitHub repository discovery, NVIDIA NIM LLM evaluation, and intelligent developer community networking too
> L20: FollowMe continuously searches for recently created repositories across your tech stack, analyzes code snippets and

## 星数曲线

```mermaid
xychart-beta
    title "madhanio/followme 星数(近 4 点)"
    x-axis ["2026-11-22", "2026-11-27", "2026-12-12", "2026-12-21"]
    y-axis "stars" 20 --> 23
    line [22, 21, 22, 22]
```

2026-11-22 22 → 2026-12-21 22（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `0c0a57f7632d` · [字段定义](../../DATASET.md)*
