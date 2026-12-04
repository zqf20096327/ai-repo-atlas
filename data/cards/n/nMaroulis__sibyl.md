# nMaroulis/sibyl

⭐ 79 · Python · Apache-2.0 · 推送 2026-11-26 · [GitHub](https://github.com/nMaroulis/sibyl) · [官网](https://nmaroulis.github.io/sibyl/) · 个人维护

**本地运行的加密资产工作区：账户、研究、交易与 AI 代理团队**

自托管加密货币工作台，整合多交易所账户、行情、策略回测与订单执行，配有专职 AI 代理团队（Sibyl 协调员及 Accountant/Analyst/Broker/Chronos 等 11 个专家代理），通过 ProtoLink 发现并咨询注册专家、汇总证据作答。前端 React、后端 Python，凭证本地加密，AI 工具只读，交易执行需显式批准。需配置语言模型方可使用 AI 功能，支持 API 模型或本地推理，旧版 Streamlit 应用已迁至 sibyl-streamlit 仓库。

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

- 11 个专职 AI 代理，各带专属提示词与类型化工具
- ProtoLink 协调员发现注册专家并汇总证据回答
- 支持 API 模型或本地推理，代理可逐个覆盖模型
- 6 种内置策略算法与走前验证、组合实验室

## 适用场景

- 在一个工作区汇总多个交易所持仓与估值历史
- 回测并走前验证策略后再人工批准执行
- 保存可复用问题生成带来源的结构化研究报告
- 配置 Telegram 等渠道接收定时简报与警报

## 场景标签

`金融量化` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L71: Ask Sibyl a question in its dedicated chat. Powered by ProtoLink, Sibyl discovers the registered specialists, choos
> L75: Each specialist has its own prompt, typed tools and page guidance. The **Ask** button opens a conversation in the p
> L93: Sibyl requires a configured language model; module specialists also offer factual tool mode. Telegram lets an expli

## 星数曲线

```mermaid
xychart-beta
    title "nMaroulis/sibyl 星数(近 4 点)"
    x-axis ["2026-11-01", "2026-11-10", "2026-11-11", "2026-12-04"]
    y-axis "stars" 76 --> 80
    line [77, 78, 79, 79]
```

2026-11-01 77 → 2026-12-04 79（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `3a8dd94d57fe` · [字段定义](../../DATASET.md)*
