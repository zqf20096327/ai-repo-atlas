# ChrisVip001/Jeeves

⭐ 113 · Rust · MIT · 推送 2026-12-06 · [GitHub](https://github.com/ChrisVip001/Jeeves) · [官网](https://github.com/ChrisVip001/Jeeves/releases) · 个人维护 · 中文 README

**本地优先个人助手：把模糊请求变成可核验、可恢复的持久任务**

以对话方式接收自然语言请求，将其转化为带审批、回执与恢复机制的持久任务，交付来源化对比、文件、已测代码或授权操作回执。架构分 Go 网关与 Rust Runtime，按租户隔离任务与数据；支持云端托管与本地自托管（just local-up）。内置 26 个工具（15 个默认开启）加 MCP 服务器，任务浏览器支持人工接管与紧急停止，每次发布由确定性可回放评测把关。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 26 个内置工具加 MCP 连接器，工具调用前后可挂自定义检查钩子
- 任务带审批流、发送回执与文件交付校验，重启后可恢复原配置
- 记忆中心：语义事实（FTS5，支持 CJK）、带日期的情景与技能，每轮本地关键词检索
- 确定性可回放 evals 门禁发布，judge 对回答质量评分

## 适用场景

- 让助手持续跟踪商品价格并在达到阈值时通知我
- 把模糊的研究需求变成带引用出处的报告并在飞书交付
- 在手机或 Mac 上审批 AI 提出的收发邮件、下单等敏感操作
- 本地自托管管理日程、邮件与文档的隐私优先助理

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L9: Tell Jeeves what you need in your own words. It can answer a quick question, compare current prices, improve a progr
> L61: Tell Jeeves what you need in your own words — even if the request is still vague. It turns an informal goal into a 
> L69: - **Act**: 26 built-in tools (15 always on, 11 behind switches) plus MCP servers (docs/configuration.md)

## 星数曲线

```mermaid
xychart-beta
    title "ChrisVip001/Jeeves 星数(近 10 点)"
    x-axis ["2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-07"]
    y-axis "stars" 45 --> 119
    line [112, 94, 51, 53, 59, 65, 102, 111, 112, 113]
```

2026-11-19 112 → 2026-12-07 113（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `64c720bf8697` · [字段定义](../../DATASET.md)*
