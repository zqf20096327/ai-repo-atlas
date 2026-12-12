# ginlix-ai/LangAlpha

⭐ 2,391 · Python · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/ginlix-ai/LangAlpha) · [官网](https://langalpha.ai) · 组织维护 · 中文 README

**让 AI agent 以受控权限研究市场并在券商账户交易的开源框架**

面向投资的 agent 工作台：围绕单个论点维护持久化 workspace，多 agent 并行研读财报、行情与宏观数据，产出 Excel 模型、PDF/HTML 报告、幻灯片与交互式仪表盘；支持定时简报与价格触发自动化，结果可投递到 Slack、Discord、Telegram、飞书、iMessage。交易侧由主机端强制权限边界，订单走单一受治理路径，可设只读/模拟/实盘，支持 Robinhood、Interactive Brokers、moomoo、Webull 四家券商。模型可接入 Claude/ChatGPT 订阅、多家 API key 或本地模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 订单路径代码开源、主机端强制执行权限与一次性执行
- 四大券商接入，能力粒度从只读到实盘可配置
- 多 agent 并行研究 + workspace 持久化（文件、会话、agent 笔记）
- 内置 DCF、comps、initiating coverage 等投研技能与图表绘制

## 适用场景

- 让 agent 按我的论点跟踪个股并在触发条件时提醒我
- 自动生成卖方风格的 initiate coverage 报告和 Excel 模型
- 在设定好的权限下让 agent 操作我的券商账户

## 场景标签

`金融量化` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Open-source AI agents that research the market, build the thesis,
> L31: Coding agents got good once they had a harness built for code: a codebase that persists, where every commit builds 
> L106: ## Agentic trading

## 星数曲线

```mermaid
xychart-beta
    title "ginlix-ai/LangAlpha 星数(近 25 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 2288 --> 2398
    line [2297, 2303, 2306, 2318, 2323, 2326, 2330, 2333, 2335, 2338, 2341, 2348, 2351, 2350, 2351, 2352, 2354, 2356, 2358, 2360, 2362, 2368, 2372, 2380, 2389]
```

2026-11-13 2,297 → 2026-12-12 2,389（+92）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `b02530d4c07a` · [字段定义](../../DATASET.md)*
