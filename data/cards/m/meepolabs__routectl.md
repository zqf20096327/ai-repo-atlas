# meepolabs/routectl

⭐ 21 · Rust · MIT · 推送 2026-12-18 · [GitHub](https://github.com/meepolabs/routectl) · 组织维护

**本地 LLM 网关：多供应商格式转换、重试与回退链**

以单个 Rust 二进制运行的本地 LLM 网关，监听 loopback，将 Anthropic Messages、OpenAI Chat Completions/Responses 三种 API 格式互译，接入方（Claude Code、Codex、SDK）指向 127.0.0.1:8787 即可使用配置的模型：订阅账号、API key 或 AWS Bedrock。提供按序回退链、多账号池（保持会话粘住单账号以维持 prompt cache）、订阅用量读取、流量仪表盘与 usage/doctor 命令。不按成本或速度自动选路；多用户、TLS、缓存层为明确非目标。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种 API 格式（Anthropic Messages、OpenAI Chat Completions/Responses）互译，含流式、工具调用与 reasoning
- 按用户定义顺序的回退链与同供应商多账号池，会话保持单账号以维持 prompt cache
- 读取订阅账号用量限额并按余量分配新会话
- 本地仪表盘展示流量、用量、成本与故障原因，附 doctor 诊断命令

## 适用场景

- 让 Claude Code 等编码工具通过订阅账号或 Bedrock 模型运行
- 为多供应商多账号配置统一的模型名映射与回退链
- 在一处查看各账号用量、估算成本与失败原因

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: routectl is a local LLM gateway. It runs on your machine and translates, routes, retries and falls back
> L7: Code, Codex, an SDK or any app that speaks the Anthropic or OpenAI API) at `127.0.0.1:8787`, and use it with
> L130: Anthropic Messages, OpenAI Chat Completions or OpenAI Responses API, so it is expected to work, but it is not

## 星数曲线

```mermaid
xychart-beta
    title "meepolabs/routectl 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-11-30", "2026-12-23"]
    y-axis "stars" 19 --> 22
    line [20, 21, 21]
```

2026-11-24 20 → 2026-12-23 21（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `4d4d6fa4945d` · [字段定义](../../DATASET.md)*
