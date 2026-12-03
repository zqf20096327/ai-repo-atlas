# steveyout/Freebies

⭐ 126 · TypeScript · 推送 2026-11-27 · [GitHub](https://github.com/steveyout/Freebies) · [官网](https://freeebies.site/) · 个人维护

**免费资源目录网站：收录验证过的免费工具与站点**

基于 Next.js 15 + React 19 的网页目录，收录经核验的免费工具、开源软件、流媒体平台、AI 工具与隐私资源。数据存储于 MySQL/MariaDB（Sequelize ORM，本地可用 SQLite），通过 Socket.IO 实时更新卡片与投票计数。资源提交走双通道：网页贡献入口或向仓库 Markdown 文件发 Pull Request，管理面板审批后自动同步至 Markdown 与数据库；管理台含 JWT 认证、限流、CSRF 防护与评论审核。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 网页贡献入口 + GitHub PR 双通道提交，审批后自动同步 Markdown 与数据库
- Socket.IO 实时同步卡片、投票计数与管理指标
- 管理面板：批量审批、分类/Markdown 同步、评论审核、安全审计日志
- 含 Cloudflare SSL、限流器、CSRF 防护等部署安全配置

## 适用场景

- 查找经过核验的免费软件、流媒体与 AI 工具站点
- 通过 PR 向目录提交新的免费资源
- 自托管一个带审核流程的资源导航站

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L2:  A curated, high-performance web directory of verified free tools, open-source software, streaming platforms, AI uti
> L14: - **Hybrid Submission Pipeline**:
> L95: 2. Edit the corresponding file in `data/<category>.md` (e.g. `data/streaming.md` or `data/ai-tools.md`).

## 星数曲线

```mermaid
xychart-beta
    title "steveyout/Freebies 星数(近 11 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-29", "2026-12-02", "2026-12-03"]
    y-axis "stars" 116 --> 127
    line [117, 118, 117, 118, 119, 120, 121, 123, 124, 126, 126]
```

2026-10-31 117 → 2026-12-03 126（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `62935bd04db8` · [字段定义](../../DATASET.md)*
