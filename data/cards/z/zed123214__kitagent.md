# zed123214/kitagent

⭐ 110 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/zed123214/kitagent) · [官网](https://github.com/zed123214/kitagent) · 个人维护 · 中文 README

**面向算子开发与性能优化的 Coding Agent**

以 LangGraph 状态机编排算子开发、验证与迭代，在同一会话中修改算子、校验精度并与基线配对测速。提供 Web 工作台、CLI、TUI 三种入口，共用 Core 运行时；支持工具调用人工审批、检查点持久化与跨重启恢复、Skills/MCP/Subagents 扩展，以及按会话创建 Pod 的 Kubernetes 沙箱。要求 Python 3.12 与 uv，Web 前端需 Node.js 22.12+ 构建，模型 API key 由用户在 .env 中自行配置。附 Ascend C 两个算子的完整优化案例。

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

- Web/CLI/TUI 三种交互入口共用 Core 运行时协议
- Graph + SQLite 支持检查点持久化、审批中断与 Core 重启后续接任务
- 按会话创建 Pod 的 Kubernetes 沙箱，支持资源限制、空闲回收
- 附 Ascend C 算子（Equal / SparseFlashAttentionGrad）实测案例与四步优化方法

## 适用场景

- 让 Agent 在会话中迭代修改算子并自动做精度校验与配对测速
- 需要人工审批工具调用、可审计执行过程的开发任务
- Core 崩溃或重启后从检查点续跑未完成的任务
- 为每个会话提供隔离的 Kubernetes 容器工作区

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3:  面向算子开发的开源 Coding Agent Harness 在一次会话里修改算子、校验精度，并与基线配对测速。
> L204: **任务路径：** 提交目标 → Core 创建任务 → 执行引擎调用模型 → 工具审批与执行 → 事件推送 → 会话结果。
> L212: |**模型接入**|Core 支持 Anthropic Messages 和 OpenAI Chat Completions，可在服务端配置模型与密钥。|

## 星数曲线

```mermaid
xychart-beta
    title "zed123214/kitagent 星数(近 13 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-12-07", "2026-12-09", "2026-12-10"]
    y-axis "stars" 83 --> 112
    line [85, 91, 98, 101, 102, 104, 105, 106, 107, 108, 109, 110, 110]
```

2026-11-11 85 → 2026-12-10 110（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `114d79f1c250` · [字段定义](../../DATASET.md)*
