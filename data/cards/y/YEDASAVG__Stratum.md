# YEDASAVG/Stratum

⭐ 52 · Rust · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/YEDASAVG/Stratum) · 个人维护

**自托管日志智能平台：用本地 AI 用自然语言查询日志并告警**

基于 Rust 的自托管日志搜索与告警工具，面向 home lab 与自建服务器用户。通过 Docker socket 自动读取容器日志，支持 HTTP 推送与文件导入（json/nginx/apache/syslog/proxmox 格式），按语义（嵌入向量）而非关键词检索，本地 AI 模型解释故障并给出修复建议；每分钟按 TOML 规则检测异常并通过 ntfy/Discord/Gotify/Slack/webhook 告警。Lite 为单容器（SQLite），Full 栈为 ClickHouse+Qdrant+NATS 多容器架构，默认本地模型经 Ollama 运行，数据不出机器；也可选 Groq 云端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 语义搜索：查询不含关键词也能命中相关日志行
- 本地 AI（Ollama）解释故障、展示证据、给出修复建议
- 每分钟异常规则检测，告警推送至 ntfy/Discord/Gotify/Slack/webhook
- Lite 单容器与 Full 分布式栈（ClickHouse/Qdrant/NATS）两种部署形态

## 适用场景

- home lab 中用自然语言排查容器故障原因
- 错误量激增时在手机上收到异常告警
- 按语义搜索历史日志并跨服务追溯根因

## 场景标签

`RAG` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L28: It finds the relevant lines by meaning, not just keywords, and an AI model explains what happened, shows the eviden
> L228: Stratum checks your logs every minute against the rules in `config/anomaly-rules.toml` and alerts you when:
> L263: 2. Each message pattern gets a small embedding, so search works by meaning

## 星数曲线

```mermaid
xychart-beta
    title "YEDASAVG/Stratum 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-19"]
    y-axis "stars" 51 --> 53
    line [52, 52]
```

2026-12-18 52 → 2026-12-19 52（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `2452d6019b67` · [字段定义](../../DATASET.md)*
