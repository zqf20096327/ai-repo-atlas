# ginlix-ai/LangAlpha

⭐ 2,372 · Python · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/ginlix-ai/LangAlpha) · [官网](https://langalpha.ai) · 组织维护

**给交易者的开源 AI 交易代理 harness：研究、建仓、监控一体**

开源的 agentic trading harness：用户提出问题后由多个并行分析师子代理读取财报、拉取行情与宏观数据并运行代码，产出 Excel 模型、PDF/HTML 报告、幻灯片与交互式仪表盘等交付物；每个论题（thesis）对应一个持久化 workspace，支持定时简报与价格触发自动化，并可按用户设定的权限边界连接四家券商（Robinhood、Interactive Brokers、moomoo、Webull）下单。提供托管版（beta）、桌面应用与 Docker/源码自托管路径，支持接入 Claude/ChatGPT 订阅或任意 API key、本地模型。Apache 2.0 许可，Python 3.13+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多分析师子代理并行研究，可中途追加指令重定向
- 按 thesis 组织的持久化 workspace，文件/对话/代理笔记跨会话留存
- 定时任务与价格触发自动化，结果可推送 Slack/Discord/Telegram/飞书/iMessage
- 订单在宿主机单一受治理路径上执行，权限与审批由代码强制

## 适用场景

- 让 AI 代理团队完成一只股票的尽调并生成 initation 报告
- 设定价格阈值和周期检查，让代理自动盯盘并推送通知
- 连接自己的券商账户，在权限边界内让代理代为下单
- 从历史研究文件构建交互式行情/财务仪表盘

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L3:  The harness for agentic trading.
> L5:  Open-source AI agents that research the market, build the thesis,
> L6:  and trade your own brokerage account within the permissions you set.

## 星数曲线

```mermaid
xychart-beta
    title "ginlix-ai/LangAlpha 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 2238 --> 2379
    line [2249, 2265, 2273, 2287, 2297, 2303, 2306, 2318, 2323, 2326, 2330, 2333, 2335, 2338, 2341, 2348, 2351, 2350, 2351, 2352, 2354, 2356, 2358, 2360, 2362, 2368, 2368]
```

2026-11-08 2,249 → 2026-12-08 2,368（+119）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `1420d7e0a435` · [字段定义](../../DATASET.md)*
