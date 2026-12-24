# open-webui/oikb

⭐ 455 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/open-webui/oikb) · 组织维护

**将多种来源内容同步到 Open WebUI 知识库的 CLI 工具**

oikb 是一个向 Open WebUI Knowledge Bases 同步数据的命令行工具，支持本地目录、GitHub/Gitea 仓库、Confluence 空间、S3 存储桶、Zotero 等 49 种来源。通过源校验和增量比对仅上传新增与修改的文件，提供单次同步、变更监听、定时调度守护进程（含 HTTP API、Webhook 触发、健康检查、Prometheus 指标与同步历史）等模式，并可作为 OpenAPI Tool Server 供 LLM 调用触发同步。要求 Open WebUI 0.9.6+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 49 种数据来源连接器（代码仓库、云存储、Wiki、工单、消息、CRM 等）
- 基于校验和差分的增量同步，仅上传新增/修改文件
- 守护进程模式：定时调度、Webhook 触发、Prometheus 指标、失败通知
- 可注册为 Open WebUI Tool Server，由 LLM 列出来源/触发同步/查询状态

## 适用场景

- 让团队 Wiki、工单和文档持续同步到 Open WebUI 知识库供问答使用
- 通过 GitHub Webhook 在仓库变更时自动触发知识库更新
- 定时调度多来源同步并用 Prometheus 监控同步状态
- 把 Zotero 文献库同步进知识库做研究问答

## 场景标签

`知识库管理` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: Keep your Open WebUI Knowledge Bases in sync. Point it at a local directory, a GitHub or Gitea repo, a Confluence sp
> L56: - **OpenAPI tool server** — add `http://oikb:8080` as a Tool Server in Open WebUI (Settings → Connections) and let 

## 星数曲线

```mermaid
xychart-beta
    title "open-webui/oikb 星数(近 21 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 421 --> 457
    line [424, 429, 430, 432, 433, 434, 436, 438, 440, 441, 443, 444, 446, 447, 448, 449, 450, 451, 452, 454, 454]
```

2026-11-25 424 → 2026-12-24 454（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `46ad30649c84` · [字段定义](../../DATASET.md)*
