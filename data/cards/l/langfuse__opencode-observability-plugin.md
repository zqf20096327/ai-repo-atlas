# langfuse/opencode-observability-plugin

⭐ 38 · TypeScript · MIT · 推送 2026-10-29 · [GitHub](https://github.com/langfuse/opencode-observability-plugin) · [官网](https://langfuse.com/) · 组织维护

**将 OpenCode 会话遥测追踪发送到 Langfuse 的插件**

OpenCode 插件，将 OpenCode 会话遥测数据发送到 Langfuse，追踪用户轮次、助手生成、工具调用、重试、推理输出、压缩输出及失败的生成步骤。兼容 OpenCode 1 与 OpenCode 2（默认入口同时支持两种版本，另有 /v1、/v2 独立入口）。要求 Node.js 22+ 与 Langfuse Cloud 或自托管 Langfuse 4.59.0+。凭据通过配置文件或环境变量提供，可设置 trace 标签。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 追踪会话全流程：用户轮次、生成、工具调用、重试、失败步骤
- 同时兼容 OpenCode 1 与 OpenCode 2 两套入口
- 凭据支持配置文件与环境变量两种方式，环境变量优先
- 支持为每条 trace 设置标签，插件选项优先于配置文件

## 适用场景

- 在 Langfuse 中查看 OpenCode 会话的调用链路与遥测
- 排查 agent 工具调用与生成失败的步骤
- 按环境与标签组织团队的会话追踪数据

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: OpenCode plugin that sends OpenCode session telemetry to Langfuse. It traces user turns, assistant generations, tool
> L27: Requires Node.js 22 or newer and Langfuse Cloud or self-hosted Langfuse 4.59.0

## 星数曲线

```mermaid
xychart-beta
    title "langfuse/opencode-observability-plugin 星数(近 4 点)"
    x-axis ["2026-11-08", "2026-11-13", "2026-11-16", "2026-12-08"]
    y-axis "stars" 34 --> 39
    line [35, 36, 38, 38]
```

2026-11-08 35 → 2026-12-08 38（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `336bbeebab7b` · [字段定义](../../DATASET.md)*
