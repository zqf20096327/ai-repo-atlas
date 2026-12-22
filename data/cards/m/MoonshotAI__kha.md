# MoonshotAI/kha

⭐ 21 · Go · NOASSERTION · 推送 2026-12-03 · [GitHub](https://github.com/MoonshotAI/kha) · 组织维护 · 中文 README

**Kimi Hosted Agents 云端 Agent 平台的 Go SDK 与 CLI 客户端**

KHA 是 MoonshotAI 官方提供的 Go SDK 与命令行客户端，面向 Kimi Hosted Agents 托管平台。开发者可用其创建与管理 Agent、Environment、Session 等资源，在云沙箱中运行长时间异步 Agent 任务；SDK 提供强类型模型、分页迭代器、SSE 流恢复、资源等待器与幂等重试，CLI 支持表格输出、事件实时流、GJSON 字段提取与交互式 YAML 编辑。注意它是托管平台的客户端，模型推理与会话状态均在云端运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零依赖 Go SDK：强类型客户端、iter.Seq2 分页、SSE 流恢复与幂等重试
- CLI 支持 live 事件流 attach、--transform GJSON 提取与交互式 YAML 编辑
- 内置 custom tool 运行器，按事件流回调解结果并防重复执行
- 为 AI 编码助手提供 kha install-skill 安装技能

## 适用场景

- 通过 CLI 或 Go 代码向 Kimi Hosted Agents 提交并跟踪异步 Agent 任务
- 实时监听 Session 事件流查看 Agent 输出与工具调用
- 为应用接入托管 Agent 平台并管理环境与凭据

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L13: **KHA** is the official Go SDK and command-line client for Kimi Hosted Agents, a managed platform for running long-
> L29: > **Note:** KHA is a client for the hosted platform, not a local agent runtime. Model inference, sandbox execution,

## 星数曲线

```mermaid
xychart-beta
    title "MoonshotAI/kha 星数(近 5 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-12-04", "2026-12-16", "2026-12-22"]
    y-axis "stars" 17 --> 22
    line [18, 19, 20, 21, 21]
```

2026-11-23 18 → 2026-12-22 21（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `28a15d1bba37` · [字段定义](../../DATASET.md)*
