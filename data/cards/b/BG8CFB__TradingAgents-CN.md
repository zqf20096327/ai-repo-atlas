# BG8CFB/TradingAgents-CN

⭐ 79 · Python · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/BG8CFB/TradingAgents-CN) · [官网](http://nas.aonas.cn:3000/dashboard) · 个人维护 · 中文 README

**面向中文投资者的多智能体 AI 股票投研分析平台**

由 BG8CFB 基于 TradingAgents 二次开发维护的投研平台，覆盖 A股/港股/美股。自研移除 LangGraph/LangChain 的双协议（Anthropic/OpenAI 兼容）编排引擎，内置 14 个角色智能体与 5 个工作流，提供选股、分析、预测验证与结算反思的知识回流闭环。数据层集成 Tushare、AKShare 等多数据源并统一入库 MongoDB。仅用于研究，不支持实盘下单。部署以 Docker Compose 为主，含在线演示站。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自研双协议 LLM 运行时，移除 LangGraph/LangChain 依赖
- 内置 14 个智能体角色与多空辩论、预测验证反思闭环
- 统一数据层覆盖 A股/港股/美股，多源回退与熔断限流
- MCP Server 接入与 Agent Skills 技能包生态

## 适用场景

- 对单只或多只股票做多智能体投研分析
- 将 AI 预测与真实行情对照做命中率与置信度校准复盘
- 在 Web UI 中编排自定义分析工作流与 Prompt
- 搭建自托管的股票研究工作台

## 场景标签

`多智能体` `金融量化` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: **面向中文市场的多智能体 AI 股票投研平台**
> L48:  - **预测验证（`Verification`）**：基于历史时点（`as_of`）防未来函数分析，到期对照真实行情自动结算并支持人工审核，统计方向命中率、收益分布以及 **Brier / ECE 置信度校准指标**。
> L150: |**模型兼容**|支持在 Web UI「系统设置 → 大模型」中动态配置任意 Anthropic 或 OpenAI 兼容服务（DeepSeek、通义千问、Claude、OpenAI、火山方舟、Gemini、SiliconFlo

## 星数曲线

```mermaid
xychart-beta
    title "BG8CFB/TradingAgents-CN 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-24", "2026-12-26"]
    y-axis "stars" 77 --> 80
    line [78, 79, 79]
```

2026-12-21 78 → 2026-12-26 79（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `f7314fe6027b` · [字段定义](../../DATASET.md)*
