# Rocketgraph/rocketgraph

⭐ 176 · TypeScript · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/Rocketgraph/rocketgraph) · [官网](https://rocketgraph.sh) · 组织维护

**读取全部日志并在出现异常行为时向运维告警的工具**

面向云基础设施的日志异常检测服务：读取接入数据源的每条日志行，将变量掩码后归一为模式，用 Postgres pg_trgm 字符 3-gram 相似度本地比对，仅对新模式批量调用 Claude 判定是否异常，输出异常原因、影响范围与处置建议并推送 Slack。支持 Grafana/Prometheus/Loki、Datadog、New Relic、CloudWatch 等数据源，提供托管服务与开源 ml/ 引擎自托管两种方式，并可通过 MCP 供 agent 查询异常、事件与原始数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 掩码+字符 3-gram 本地比对，仅新模式进入批量 LLM 判定（每批一次调用）
- 读取全部日志行而非采样，无需手工编写规则或阈值
- 通过托管 MCP 服务器（OAuth 2.1）向 agent 提供异常、事件、日志查询等工具
- 开源 ml/ 引擎包含 Drain3 模板、Isolation Forest 与 Half-Space-Trees

## 适用场景

- 接入已有 Grafana/Datadog 栈后自动发现新出现的异常日志模式
- 在 Slack 中接收并追问异常事件的根因与影响范围
- 用 agent 通过 MCP 查询服务健康与代码变更关联
- 无凭据时直接丢入日志文件做异常检测

## 场景标签

 · 领域:云基础设施/可观测性

## 证据(README 行号)

> L7:  Alerts you when your logs start acting weird.
> L29:  Behavioural intelligence for cloud infrastructure: learns how every service normally behaves and catches the momen
> L48: 3. **Only patterns that look new go to Claude**, in one call per batch, never one per line. Claude judges whether e

## 星数曲线

```mermaid
xychart-beta
    title "Rocketgraph/rocketgraph 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-31"]
    y-axis "stars" 175 --> 178
    line [177, 176, 176]
```

2026-12-01 177 → 2026-12-31 176（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `a3994e7ac72b` · [字段定义](../../DATASET.md)*
