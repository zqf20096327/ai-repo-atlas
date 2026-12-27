# antgroup/ai-vision

⭐ 106 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/antgroup/ai-vision) · [官网](https://antgroup.github.io/ai-vision/) · 组织维护 · 中文 README

**自托管的 AI agent 观测与诊断平台**

开源、自托管的 agent 可观测性平台，基于 OpenTelemetry 追踪 agent 会话、模型调用、工具/MCP 调用、记忆检索与决策路径，提供 trace 检索、token 用量与成本估算、多 trace 对比，以及可调度的规则检查与 Quality Board 诊断流程。个人用 All-in-One 单容器部署（内嵌 seekdb），团队部署用 Docker/Kubernetes 加 OceanBase CE，兼容 Langfuse SDK 并支持导入自托管 Langfuse v3 历史。可选 Privacy 模式在本机过滤提示与响应内容。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- trace 检索、调用树与子 agent 分支下钻，含 token 用量与成本估算
- MCP、Skill、记忆与决策的专用视图（beta）
- 内置规则检查可调度运行，Quality Board 跟踪 BadCase 并回溯到记录步骤
- 兼容 Langfuse SDK，All-in-One 单容器约 200 MiB 压缩镜像

## 适用场景

- 对比同一任务两次运行的 trace，定位耗时与 token 增长的原因
- 排查 agent 失败的工具调用并确认修复是否复现
- 团队共享空间内按角色管理 agent 观测数据与诊断

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L5:  Ant AI Vision is an open-source, self-hosted platform for agent observability and diagnostics.
> L88: ## ⚖️ How does it compare with Langfuse?
> L101: **Already instrumented with Langfuse?** Reuse a supported SDK and send new traces to Ant AI Vision. See the integr

## 星数曲线

```mermaid
xychart-beta
    title "antgroup/ai-vision 星数(近 24 点)"
    x-axis ["2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 16 --> 114
    line [24, 25, 26, 27, 28, 29, 40, 55, 58, 59, 60, 63, 65, 66, 68, 70, 71, 72, 73, 79, 97, 104, 106, 106]
```

2026-11-28 24 → 2026-12-27 106（+82）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `58b2666a679f` · [字段定义](../../DATASET.md)*
