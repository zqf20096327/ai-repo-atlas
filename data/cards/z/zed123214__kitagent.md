# zed123214/kitagent

⭐ 108 · Python · MIT · 推送 2026-11-25 · [GitHub](https://github.com/zed123214/kitagent) · [官网](https://github.com/zed123214/kitagent) · 个人维护 · 中文 README

**算子开发与性能优化的 Coding Agent 运行时**

以对话驱动算子开发任务的 Agent 运行时：Web 工作台、CLI 与 TUI 三种入口共用一个 Core，通过 Loop 或 LangGraph 引擎编排模型与工具调用，支持人工审批、工具时间线追踪、会话记忆与检查点恢复。工具环境可选本地执行或按会话创建 Kubernetes 沙箱 Pod。面向算子开发与性能优化场景，配套 Equal 与 SparseFlashAttentionGrad 的 Ascend C 工程案例与四步优化方法。安装要求 Python 3.12、uv，Web 工作台需 Node.js 22.12+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Web/CLI/TUI 三种入口共用 Core 与运行时协议
- Loop 与可选 LangGraph 双执行引擎，支持 SQLite 检查点与跨进程恢复
- 工具调用人工审批与按会话授权撤销机制
- 按会话组织的 Kubernetes 沙箱，含资源限制与空闲回收

## 适用场景

- 让 Agent 协助实现并验证算子（如 Equal 广播优化）
- 对照基线测量算子性能并生成开发报告
- 需要人工审批工具调用的多轮开发会话
- 用 Kubernetes 沙箱隔离多会话执行环境

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3:  面向算子开发与验证的开源 Agent 运行时
> L165: 在 **Web 工作台**中对话、审批和查看报告，在 **CLI** 中提交任务与接入脚本，在 **Textual TUI** 中进行终端交互。三种入口共用运行时协议，任务执行和会话状态由 Core 管理。
> L207: |**模型接入**|Core 支持 Anthropic Messages 和 OpenAI Chat Completions，可在服务端配置模型与密钥。|

## 星数曲线

```mermaid
xychart-beta
    title "zed123214/kitagent 星数(近 12 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28"]
    y-axis "stars" 67 --> 111
    line [70, 85, 91, 98, 101, 102, 104, 105, 106, 107, 108, 108]
```

2026-11-10 70 → 2026-11-28 108（+38）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `063b576feea7` · [字段定义](../../DATASET.md)*
