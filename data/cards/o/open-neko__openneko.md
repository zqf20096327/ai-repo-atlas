# open-neko/openneko

⭐ 26 · Go · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/open-neko/openneko) · [官网](https://openneko.app) · 个人维护

**自托管的开源 AI 运营平台：连接企业数据回答问题、跑流程并执行待批操作**

自托管的 AI 运营平台：通过 DeepORG（原 GraphJin）GraphQL 网关连接企业数据库、文件与外部 API，用户用自然语言提问获得基于自有数据的表格图表回答，可将重复检查固化为定时/事件触发的 workflow 与 watcher；对其他系统的写操作（Slack、Gmail、Shopify、Magento 等）以草稿形式提交管理员审批并留存决策记录。LLM 提供方可自由更换，凭证存于加密密钥库。提供 Docker 安装脚本、原生安装（需 PostgreSQL 16）与 demo/prod/dev 三种栈模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言问答与定时 workflow、watcher（如库存低于补货点告警）
- 写操作需管理员审批，所有提案/决策/结果留痕
- LLM 提供方可替换，模型不接触密钥
- MCP 端点供 Claude、Codex 等客户端经 OAuth 接入

## 适用场景

- 让 AI 基于公司数据库回答经营问题并展示底层查询
- 把每天重复的数据检查固化为定时工作流
- 跨系统写操作（发邮件、改订单备注）走审批流执行

## 场景标签

`数据分析` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9: **OpenNeko is open-source AI for running day to day company operations. It can connect to every data system within t
> L83: - **Any LLM provider.** The Ax agent runs with Anthropic, OpenAI, Google, Ollama and other compatible providers. Yo
> L41: - **Answers from your data, in chat.** Ask *"Which territories drove this week's revenue drop?"* and get tables and

## 星数曲线

```mermaid
xychart-beta
    title "open-neko/openneko 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-12-02", "2026-12-03", "2026-12-25"]
    y-axis "stars" 21 --> 27
    line [22, 25, 26, 26]
```

2026-11-26 22 → 2026-12-25 26（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `b6723f9f5498` · [字段定义](../../DATASET.md)*
