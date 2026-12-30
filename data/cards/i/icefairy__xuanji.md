# icefairy/xuanji

⭐ 15 · JavaScript · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/icefairy/xuanji) · [官网](https://icefairy.github.io/xuanji/) · 个人维护 · 中文 README

**个人/小团队自用的 Go 单二进制 AI 网关，统一多家上游入口**

用 Go 编写的轻量 AI 网关，提供 OpenAI 与 Anthropic 双协议统一入口，面向个人与小团队自用，不含计费、用户管理等运营功能。汇聚多家上游后按计费层级、权重、优惠时段、延迟四级规则自动分流，失败自动切换与熔断。配置全存 SQLite，通过内嵌 Vue 页面 CRUD 即热重载；支持思考等级归一化翻译、思考链缓存回传、SystemOne 决策协议透传与请求统计观测。需从源码构建或 Docker 部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI + Anthropic 双协议原生入口，流式 SSE 逐行透传
- 成本优先路由：免费>包月>按量，同层按权重/折扣时段/延迟调度
- 思考深度归一化：下游统一 reasoning_effort，网关按模型族翻译
- SQLite 全配置热重载，内嵌 Vue 管理页，单二进制零外部依赖

## 适用场景

- 给 Claude Code、OpenCode 等多个 AI 工具一个统一入口并管理各家 API Key
- 把免费渠道、包月渠道和按量付费渠道按成本优先级自动调度
- 多个客户端用不同思考模型时统一用 reasoning_effort 参数控制思考强度
- 统计各 API Key 与上游的用量、成功率与延迟，给上游配故障告警

## 场景标签

`模型网关` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L12: > **OpenAI / Anthropic 协议汇聚 · 负载 · 分流网关**
> L18: **它是 one-api / new-api / LiteLLM / Portkey / Kong AI Gateway 等网关的轻量替代品**：同样解决"多家上游统一入口、API Key 管理、成本控制、故障切换"，但体积、依赖
> L20: > **🎯 定位：个人 / 小团队自用**。没有计费、用户管理、配额兑换码等运营功能，短期内也不打算加入——它是给你自己的 AI 工作流做统一入口与成本调度的，不是给多用户做计费分发的。按 API Key 的用量统计（请求数 / 

## 星数曲线

```mermaid
xychart-beta
    title "icefairy/xuanji 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-21", "2026-12-30"]
    y-axis "stars" 13 --> 16
    line [14, 15, 15]
```

2026-12-01 14 → 2026-12-30 15（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `f197490e81e4` · [字段定义](../../DATASET.md)*
