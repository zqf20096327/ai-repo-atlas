# AienTech/dossier

⭐ 6,402 · TypeScript · AGPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/AienTech/dossier) · [官网](https://dossier.aien.me) · 组织维护

**自托管求职应用：一个档案生成定制简历与求职信并全程追踪**

自托管单人求职与简历构建应用：将职业经历存为单一档案，读取职位描述做匹配分析，仅用档案中的事实生成定制简历与求职信（缺失项显示为差距而非编造），可聊天修改、导出 PDF/Word，并以看板追踪从草稿到录用。支持 Docker、CapRover、Coolify 等部署，AI 模型可选本地（Ollama/LM Studio）或托管 API；仅限桌面浏览器，单用户无账号系统。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 简历与求职信仅使用档案内事实，缺失项标注为差距
- AI 模型可选本地 Ollama/LM Studio 或 OpenAI 兼容/Anthropic/Mistral API
- 职位聚合搜索（JSearch/Adzuna/FreeHire 等）与每日定时 Job agent
- MCP 连接器支持从 Claude 搜索职位并保存草稿
- 提供 Windows/Linux 桌面应用与 PostgreSQL/SQLite 两种数据存储

## 适用场景

- 针对每个职位生成定制简历和求职信
- 看板追踪每份申请从草稿到录用的进度
- 本地运行模型让求职数据保留在自己服务器上
- 通过 Claude 或 n8n 以 MCP 方式操作求职流程

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L13: Dossier keeps your career history in one profile and turns it into a clean resume. For every job you apply to, it r
> L15: It's for one person on a small server: one password, your data in your own PostgreSQL database (or a single SQLite 

## 星数曲线

```mermaid
xychart-beta
    title "AienTech/dossier 星数(近 27 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 5492 --> 6484
    line [5574, 5589, 5611, 5622, 5624, 5630, 5645, 5741, 5849, 5894, 5913, 5944, 5973, 5987, 6005, 6069, 6162, 6214, 6268, 6296, 6315, 6338, 6343, 6357, 6369, 6398, 6402]
```

2026-12-02 5,574 → 2026-12-31 6,402（+828）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `e86bc73e375a` · [字段定义](../../DATASET.md)*
