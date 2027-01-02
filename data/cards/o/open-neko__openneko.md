# open-neko/openneko

⭐ 26 · Go · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/open-neko/openneko) · [官网](https://openneko.app) · 个人维护

**自托管 AI 平台：企业用自有数据运营日常业务**

连接公司内部数据系统的自托管 AI 平台：用自然语言提问并获得基于自有数据的表格与图表回答，把重复检查固化为定时或事件触发的 workflow，跨系统变更以 draft action 形式等待人工批准，并记录每次提案、决定与结果。数据经 DeepORG（原 GraphJin）GraphQL 网关只读接入；LLM 提供方可随时更换；记忆与规则存于用户自己的 Postgres。Apache-2.0，提供安装脚本、Docker 栈与原生安装。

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

- 聊天机器人以本人权限回答业务问题、运行 workflow 并提议操作
- 自然语言定义 watcher，条件满足时通知（如库存低于订货点）
- 动作需审批：Slack/Gmail/Sheets/Shopify/Magento 等，带触发依据
- 沙箱化 agent runner，凭证存加密 secrets store，模型不见密钥

## 适用场景

- 让员工用自然语言查询业务数据并生成图表
- 把库存/订单类重复检查固化为定时 workflow
- 跨系统写操作经人工审批后自动执行
- 在一台 VM 上为多个小客户运行隔离实例

## 场景标签

`聊天机器人` `数据分析` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L10: **OpenNeko is open-source AI for running day to day company operations. It can connect to every data system within 
> L46: - **Answers from your data, in chat.** Ask *"Which territories drove this week's revenue drop?"* and get tables and
> L88: - **Any LLM provider.** The Ax agent runs with Anthropic, OpenAI, Google, Ollama and other compatible providers. Yo

## 星数曲线

```mermaid
xychart-beta
    title "open-neko/openneko 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 25 --> 27
    line [26, 26]
```

2026-12-04 26 → 2027-01-02 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `2bb9cc50690b` · [字段定义](../../DATASET.md)*
