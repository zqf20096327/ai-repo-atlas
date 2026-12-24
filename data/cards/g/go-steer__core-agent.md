# go-steer/core-agent

⭐ 11 · Go · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/go-steer/core-agent) · [官网](https://go-steer.github.io/core-agent/) · 组织维护

**基于 Google ADK 的可复用 Go 多轮 LLM agent 基础库**

构建在 Google Agent Development Kit 上的 Go 库与 CLI，提供 agent 运行的底层接线：多 provider 接入（Gemini API、Vertex AI、Anthropic Claude 及 vllm/ollama 等配置型 provider）、MCP 集成、Claude 兼容 skills、权限门控、持久会话（SQLite/Postgres/MySQL）、远程 attach API 与多会话 daemon。内置文件/搜索/shell 工具目录与子 agent 机制，附带 K8s 事件分诊 sidecar。面向在其上构建自身工具与产品逻辑的下游 Go 项目。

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

- 多 provider：Gemini API/Vertex AI、Anthropic API/Vertex，另有 vllm/ollama 等配置 profile
- MCP 声明式配置（stdio/Streamable HTTP）并经权限门控路由
- 权限模式（ask/auto/plan/yolo 等）与 plan-first 强制执行原语
- 持久会话、审计日志、崩溃恢复与远程 attach/多会话 daemon

## 适用场景

- 为 Go 项目搭建多轮 LLM agent 而不必自建 provider/MCP/权限接线
- 无人值守 agent 任务需要预算控制与崩溃断点恢复
- 运维团队远程 attach、审计与中断受控的 agent 会话
- K8s 集群事件自动分诊（诊断→修复→验证循环）

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: A production-grade Go substrate for multi-turn LLM agents, built on the Google Agent Development Kit. Ships the wiri
> L24: - Built-in provider profiles via `go-steer/core-models` (`openai`, `xai`, `vertex-maas`, `sap-ai-core`, `vllm`, `sg

## 星数曲线

```mermaid
xychart-beta
    title "go-steer/core-agent 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-22", "2026-12-24"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-11-30 10 → 2026-12-24 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `a3e09c094771` · [字段定义](../../DATASET.md)*
