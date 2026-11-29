# yanstd888/threads-auto-poster

⭐ 61 · TypeScript · Apache-2.0 · 推送 2026-11-05 · [GitHub](https://github.com/yanstd888/threads-auto-poster) · [官网](https://threads.aiclub.ai.id/) · 个人维护

**自托管的 Threads 排程发布台，带可选 AI 草稿与人工审批**

面向创作者、营销者、开发者和小团队的 Threads 内容工作台：维护经审批的 HTTPS 来源库，覆盖草稿、审批、排程、发布与审计全流程，默认人工审批并带 kill switch。AI 部分为可选的 Hermes Agent CLI 集成，Provider 与模型由使用者配置，格式异常输出会被拒绝。数据存 SQLite（WAL、备份/恢复脚本），通过 Meta 官方 OAuth 发布，不做抓取或浏览器自动化。核心排程功能不依赖 AI 组件即可运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 来源库+内容支柱+排程审批的完整发布工作流
- 可选 Hermes Agent CLI 生成草稿，provider/model 可配置
- Threads OAuth 加密令牌存储，Reply Agent 默认关闭且仅审批发布
- SQLite WAL、备份/恢复脚本、kill switch 与审批默认保护

## 适用场景

- 在自己服务器上统一管理 Threads 排程与发布
- 让 AI 起草内容但保留人工审批后再发布
- 小团队按内容支柱和来源库规划日常发帖

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L38: - **AI is optional** — the dashboard, scheduling, sources, backups, and Threads connection can run without the cont
> L102: The content agent is not required for the core product. You can use the source registry, dashboard, scheduling con
> L106: Threads Auto Poster currently supports **Hermes Agent** as its CLI content-generation runtime. More integrations s

## 星数曲线

```mermaid
xychart-beta
    title "yanstd888/threads-auto-poster 星数(近 9 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-30", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-19", "2026-11-22", "2026-11-29"]
    y-axis "stars" 34 --> 64
    line [36, 37, 38, 47, 36, 61, 62, 61, 61]
```

2026-10-27 36 → 2026-11-29 61（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `4d7f0738d9d2` · [字段定义](../../DATASET.md)*
