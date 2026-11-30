# zed123214/kitagent

⭐ 108 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/zed123214/kitagent) · [官网](https://github.com/zed123214/kitagent) · 个人维护 · 中文 README

**面向算子开发与性能优化的 Coding Agent**

以 LangGraph 状态机编排算子开发工作流：修改算子实现、运行精度测试、与基线配对测速，并按结果迭代候选或保留基线。提供 Web 工作台、CLI 与 TUI 三种入口，支持工具调用人工审批、会话恢复、Skills/MCP/Subagents 扩展，可选 Kubernetes 沙箱按会话创建 Pod。通过 Anthropic 或 OpenAI 兼容接口接入模型，README 给出 Equal 与 SparseFlashAttentionGrad 在 Ascend 910B3 上的案例与工程验收数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LangGraph 状态机实现精度检查、性能对比、条件路由与人工审批工作流
- 配对实测筛选候选：基线与候选交替采样，输出 JSON 运行报告
- Web/CLI/TUI 共用 Core 运行时，支持事件回放与会话恢复
- 可选 Kubernetes 沙箱，按会话创建 Pod 并支持资源限制与空闲回收

## 适用场景

- 在 Ascend 等平台上迭代优化算子实现并验证精度与性能
- 需要人工审批工具调用的开发自动化任务
- 为算子优化沉淀可复用的 Skills 工作流程
- 在 Kubernetes 中为多会话提供隔离的执行工作区

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3:  面向算子开发的开源 Coding Agent Harness 在一次会话里修改算子、校验精度，并与基线配对测速。
> L178: 默认的 Loop 引擎负责模型与工具调用。需要显式编排时，可选用基于 LangGraph 的 Graph 引擎。启用 **Graph + SQLite + Local** 后，可保存执行检查点与审批中断，在 Core 重启后续接
> L198: |**模型接入**|Core 支持 Anthropic Messages 和 OpenAI Chat Completions，可在服务端配置模型与密钥。|

## 星数曲线

```mermaid
xychart-beta
    title "zed123214/kitagent 星数(近 12 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-30"]
    y-axis "stars" 67 --> 111
    line [70, 85, 91, 98, 101, 102, 104, 105, 106, 107, 108, 108]
```

2026-11-10 70 → 2026-11-30 108（+38）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `570415b95d1b` · [字段定义](../../DATASET.md)*
