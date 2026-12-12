# Inia-AI/inia

⭐ 3 · C# · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/Inia-AI/inia) · [官网](https://www.inia.ai) · 组织维护

**面向分析师的文档生成带引用草稿报告平台**

Inia AI 将一批文档转换为书面报告：分析师用工作流编辑器预先设计报告流程，用户上传文档后平台在工作流上运行（含沙箱中的 Agent 块），产出草稿报告，其中数字链接到声明该内容的页面。平台由 API 与管理应用、Vue 前端、agent-runtime 三部分组成，可用 Docker 一条命令自托管启动（依赖 PostgreSQL），也可通过 app.inia.ai 托管服务按次付费使用。开放版为 Apache 2.0，完整版另行提供校验、匿名化等付费功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 分析师一次性设计报告工作流，新案例上传文档即可运行
- 草稿报告中的数字链接到声明其内容的页面
- Agent 块在沙箱服务中运行
- 一条 docker compose 命令构建并启动三组件加 PostgreSQL

## 适用场景

- 信贷风险分析中从文档集生成带出处的草稿报告
- 对冲基金与私募监控场景的文档分析工作流
- 自托管平台让团队上传文档批量产出报告

## 场景标签

`工作流自动化` `AI 写作` `金融量化` · 领域:效率与自动化

## 证据(README 行号)

> L3: Inia AI™ turns a set of documents into a written report. An analyst designs the report once, as a
> L5: and the user gets a draft report whose figures link to the pages that state them.
> L24: You need Docker, and an Anthropic API key or an AWS account with Amazon Bedrock. The first start

## 星数曲线

```mermaid
xychart-beta
    title "Inia-AI/inia 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-03 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `46b1cc7b477b` · [字段定义](../../DATASET.md)*
