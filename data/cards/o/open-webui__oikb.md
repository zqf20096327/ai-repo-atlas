# open-webui/oikb

⭐ 433 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/open-webui/oikb) · 组织维护

**将多源文档增量同步到 Open WebUI 知识库的 CLI 工具**

oikb 是 Open WebUI 官方生态中的知识库同步命令行工具：把本地目录、代码仓库、Wiki、云存储、工单系统、Zotero 等 48 类来源的内容同步到 Open WebUI Knowledge Bases，基于源端校验和做增量差异对比，仅上传新增与修改的文件。提供单次同步、目录监听、定时调度 daemon（含 HTTP API、Webhook、健康检查、Prometheus 指标、失败通知）等运行模式，并可作为 OpenAPI Tool Server 供 Open WebUI 中的 LLM 触发同步。要求 Open WebUI 0.9.6+。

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

- 48 类数据源连接器（GitHub/Confluence/S3/Zotero/Jira/Slack 等）
- 基于校验和差异的增量同步，仅上传新增与修改文件
- daemon 模式：定时调度、Webhook、健康检查、Prometheus 指标
- 作为 OpenAPI Tool Server 供 Open WebUI 内 LLM 触发同步与查询状态

## 适用场景

- 让本地文档目录与 Open WebUI 知识库保持实时同步
- 定时把 Confluence/GitHub Wiki 等企业知识源同步进 RAG 知识库
- 通过 Webhook 在源变更时自动触发知识库更新

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L3: Keep your Open WebUI Knowledge Bases in sync. Point it at a local directory, a GitHub or Gitea repo, a Confluence sp
> L55: - **OpenAPI tool server** — add `http://oikb:8080` as a Tool Server in Open WebUI (Settings → Connections) and let 

## 星数曲线

```mermaid
xychart-beta
    title "open-webui/oikb 星数(近 20 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-20", "2026-11-21", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 388 --> 437
    line [394, 395, 396, 397, 398, 399, 392, 413, 417, 418, 419, 420, 422, 423, 424, 429, 430, 432, 433, 433]
```

2026-10-28 394 → 2026-11-30 433（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `b9c204f72d21` · [字段定义](../../DATASET.md)*
