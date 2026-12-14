# huifer/local-router

⭐ 5 · Rust · MIT · 推送 2026-12-11 · [GitHub](https://github.com/huifer/local-router) · [官网](https://github.com/huifer/local-router#readme) · 个人维护 · 中文 README

**本地 AI 网关：为编码 agent 统一接入多个模型提供方**

以单个 Rust 二进制交付的本地 AI 网关，将多个模型提供方置于同一进程之后，为 Claude Code、Codex、Gemini CLI、OpenCode 等编码 agent 提供统一路由与可观测的 API。核心机制包括：OpenAI Chat/Responses、Anthropic Messages、Gemini 之间的协议翻译（任意入站×上游组合）、带故障转移与多 key 轮换的路由分组、429 冷却与 RPM/TPM 限额、span 树形式的会话溯源、JSONL+SQLite 的用量与计费记录、Prometheus/OTLP 导出、React 控制台与 CLI，以及多节点级联部署。源码构建需 Rust 1.89+ 与 Node.js 24+（仅控制台需要），另提供 Docker 镜像；明确不提供桌面客户端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 Rust 二进制包含网关、React 控制台与 CLI
- 四类协议任意入站×上游组合翻译，同协议时正文原样中继（保留 prompt caching 断点等）
- 路由分组支持 order/rotate/usage/smart/weight、故障转移、粘性会话与场景路由
- 会话→请求→上游的 span 树溯源与 JSONL+SQLite 用量计费记录

## 适用场景

- 为多个编码 agent 配置统一入口，按场景路由到不同模型分组
- 聚合多个提供方 key 并管理每日/每月 token 与美元预算
- 通过控制台与 Prometheus/Grafana 栈观测会话、用量与上游调用
- 多台机器各跑一个网关节点并级联为上游提供方

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: A local AI gateway that puts all of your model providers behind one process and
> L11: - **One Rust binary**: gateway, React console, and CLI.
> L48: This project is an independent web and CLI implementation. It does not provide

## 星数曲线

```mermaid
xychart-beta
    title "huifer/local-router 星数(近 3 点)"
    x-axis ["2026-12-07", "2026-12-13", "2026-12-14"]
    y-axis "stars" 2 --> 6
    line [3, 5, 5]
```

2026-12-07 3 → 2026-12-14 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `a61268db6f52` · [字段定义](../../DATASET.md)*
