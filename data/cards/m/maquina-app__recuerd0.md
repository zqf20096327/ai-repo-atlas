# maquina-app/recuerd0

⭐ 29 · Ruby · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/maquina-app/recuerd0) · [官网](https://recuerd0.ai) · 个人维护

**自托管知识库：保存与版本化 AI 对话中的知识**

自托管的 Web 应用，把与 LLM 对话中提取的知识保存为 Markdown 记忆，按工作区组织，提供 FTS5 全文检索（AND/OR/NOT、短语与列过滤）、记忆版本管理（分支、比较、合并）、REST API（Bearer 认证、两级权限）、置顶、多用户邀请与单/多租户部署模式。技术栈为 Rails + SQLite，无 Node.js、Redis 等外部依赖，通过 Docker 与 Kamal 部署，另提供 CLI 客户端与 Claude Code agent skill 集成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Markdown 记忆的工作区管理，含归档与软删除
- 记忆版本化：可从任意版本分支、比较历史、合并
- FTS5 全文检索支持布尔运算与列过滤
- REST API 提供完整 CRUD 与两级权限

## 适用场景

- 把与 LLM 的对话沉淀为跨会话可检索的知识库
- 团队共享 AI 对话产出并分角色协作管理
- 通过 REST API 程序化读写记忆内容

## 场景标签

`知识库管理` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L9: recuerd0 is a self-hostable web application for managing knowledge extracted from AI conversations. It stores Markdo
> L11: Use it to build a persistent knowledge base from your interactions with LLMs -- so context survives across sessions
> L16: - **Memory versioning** -- branch from any version, compare history, consolidate

## 星数曲线

```mermaid
xychart-beta
    title "maquina-app/recuerd0 星数(近 3 点)"
    x-axis ["2026-11-29", "2026-12-19", "2026-12-28"]
    y-axis "stars" 27 --> 30
    line [28, 29, 29]
```

2026-11-29 28 → 2026-12-28 29（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `e82931d0d886` · [字段定义](../../DATASET.md)*
