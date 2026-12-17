# congwa/embedease-ai

⭐ 88 · Python · 推送 2026-12-12 · [GitHub](https://github.com/congwa/embedease-ai) · [官网](https://embedease-ai.sub2.org/) · 个人维护 · 中文 README

**给电商网站接入 AI 客服：商品推荐、FAQ 答复与人工接管**

前后端分离的 AI 客服系统：后端 Python + LangChain，前端 Next.js/React，提供管理后台、对话界面与可嵌入任意网站的悬浮客服组件。内置商品推荐、FAQ、知识库、自定义四种 Agent 类型，支持多 Agent Supervisor 编排、16 个中间件、用户画像/事实记忆/知识图谱三层记忆。人工客服经企业微信或 Webhook 推送接入对话，工作台支持接管、消息编辑与撤回。部署依赖 Docker 与 LLM API Key；标注响应速度、转化率提升的数据来源未说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四种 Agent 类型：商品推荐 / FAQ / 知识库 / 自定义
- 多 Agent Supervisor 编排与 16 个可独立控制的中间件
- 企业微信/Webhook 推送 + 客服工作台人工接管
- 一行 script 标签嵌入网站的悬浮客服组件

## 适用场景

- 给我的电商网站加一个能推荐商品、按预算筛选的客服窗口
- 匿名访客咨询时让客服收到企业微信推送并及时接管
- 把公司 FAQ 和文档接入问答机器人，答不上来转人工

## 场景标签

`聊天机器人` `多智能体` `知识库管理` · 领域:Agent 开发

## 证据(README 行号)

> L30: **EmbedeaseAI Agent** 是一个**智能商品推荐系统**，就像你网站上的"金牌客服"：
> L63: |🔀 **多 LLM 支持**|一键切换 OpenAI / DeepSeek / SiliconFlow 等|
> L269: ## 🚀 快速开始（3 分钟部署）

## 星数曲线

```mermaid
xychart-beta
    title "congwa/embedease-ai 星数(近 9 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-21", "2026-11-25", "2026-11-28", "2026-12-02", "2026-12-09", "2026-12-13", "2026-12-17"]
    y-axis "stars" 78 --> 89
    line [79, 80, 81, 83, 84, 86, 87, 88, 88]
```

2026-11-18 79 → 2026-12-17 88（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `bd07da1fa7f6` · [字段定义](../../DATASET.md)*
