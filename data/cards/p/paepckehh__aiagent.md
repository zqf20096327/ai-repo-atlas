# paepckehh/aiagent

⭐ 21 · Go · BSD-3-Clause · 推送 2026-12-13 · [GitHub](https://github.com/paepckehh/aiagent) · [官网](https://paepcke.de/aiagent) · 个人维护

**订阅服务邮件的本地预过滤与 AI 取消/保留判定代理**

处理订阅服务入站邮件的 Go 命令行工具与库：先用纯 Go 本地预检（发件人、域名、语言校验与隐私清洗）过滤邮件，此阶段不消耗模型 token；通过的邮件交给决策模型判定 cancel 或 keep，输出带置信度与原因的结构化 JSON 结论，并按客户语言草拟回复交人工审阅，工具本身不发送邮件。支持 OpenRouter 云端或 Ollama/omlx 等本地 chat completions 端点，提供 go install 安装与库接口，Decider/Replier 可接自有模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 本地预检在调用模型前过滤垃圾与无关邮件，零模型 token
- 决策输出带置信度与原因的 JSON（cancel/keep）
- OpenRouter 云端与 Ollama/omlx 本地端点可通过环境变量切换
- 回复按客户语言草拟（84 种语言），由人工审阅后发送

## 适用场景

- 自动化处理订阅服务的取消请求邮件
- 在调用付费模型前拦截垃圾与伪造发件人邮件
- 对客户邮件按客户语言草拟回复并由人工审阅

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L16: An inbound email is checked, scrubbed and judged on your own machine before any model is called,
> L17: then a decision model answers cancel or keep and a reply is drafted for human review.

## 星数曲线

```mermaid
xychart-beta
    title "paepckehh/aiagent 星数(近 3 点)"
    x-axis ["2026-11-21", "2026-12-10", "2026-12-20"]
    y-axis "stars" 19 --> 22
    line [20, 21, 21]
```

2026-11-21 20 → 2026-12-20 21（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `e058ad06536c` · [字段定义](../../DATASET.md)*
