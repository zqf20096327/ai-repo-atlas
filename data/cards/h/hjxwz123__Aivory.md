# hjxwz123/Aivory

⭐ 117 · Go · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/hjxwz123/Aivory) · [官网](https://docs.aivorygo.com) · 个人维护

**自托管 AI 工作区：对话、研究、知识库与团队协作一站管理**

面向个人与团队的自托管 AI 工作区，将对话、研究、创作与共享知识整合在一起：支持按任务选用不同模型、按项目组织讨论、基于团队文档构建知识库并在对话中引用带出处的段落，提供个人/团队双工作区与管理面板（模型服务配置、成员权限、用量限制、活动与成本查看、备份迁移）。部署需 Docker 24 及以上与 Docker Compose 插件，提供个人版（单 SQLite）与团队版两种 profile，Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多步工具调用、持久化 Python 沙箱、RAG 与 Deep Research 能力
- 个人与团队工作区分离，支持成员邀请与共享协作
- 管理面板集中配置模型服务、成员权限、用量限制与成本查看
- 个人版使用单一 SQLite 数据库，数据存于 DATA_DIR

## 适用场景

- 自建一个数据和模型选择可控的 AI 对话与研究平台
- 团队共享文档知识库并在对话中引用来源
- 在同一工作流内完成信息检索并生成报告/表格/演示文稿
- 个人服务器单实例部署，与团队部署区分配置

## 场景标签

`RAG` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L7: Aivory is a self-hosted AI workspace for individuals and teams. It brings conversations, research, creation, and sha
> L16: - **Research and creation:** Search for information, review web pages and documents, and ask follow-up questions in
> L55: The OpenAI-compatible endpoint A2Agent was tested with `deepseek-v4-flash` using Chat Completions, including stream

## 星数曲线

```mermaid
xychart-beta
    title "hjxwz123/Aivory 星数(近 5 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-28", "2026-12-06", "2026-12-07"]
    y-axis "stars" 114 --> 120
    line [115, 119, 118, 117, 117]
```

2026-11-07 115 → 2026-12-07 117（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `9a8d4abe7f89` · [字段定义](../../DATASET.md)*
