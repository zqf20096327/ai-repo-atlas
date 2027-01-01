# piomin/ai-software-factory

⭐ 347 · Python · 推送 2026-12-30 · [GitHub](https://github.com/piomin/ai-software-factory) · 个人维护

**在 K8s/OpenShift 上把 GitHub issue 自动转成 PR 的自托管流水线工厂**

自托管的软件工厂：Tekton Triggers 接收 GitHub issue、评论与 PR review 事件，触发 Tekton pipeline，由编码 agent（默认 OpenCode，可选 Claude Code）在 OpenShell 沙箱 pod 中读取需求、开分支并创建 PR，等待人工审批后自动合并。模型由集群内 vLLM 服务（OpenAI 兼容 API，张量并行 2 GPU，NVFP4 量化，面向 Blackwell GPU），代码与 issue 文本不出集群。需求扫描 CronJob 按依赖顺序拆分任务 issue，同时最多 3 个。安装依赖 OpenShift 集群、GPU 节点与多个 Operator。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- issue/评论/PR review 三类事件各自对应一条 Tekton pipeline，自动产出计划、分支与 PR
- agent 默认 OpenCode，可通过 pipeline 参数切换为 claude-code，共用同一本地模型
- 每次 agent 运行在 Agent Sandbox operator 创建的沙箱 pod 中，网络策略限定可访问主机
- vLLM 提供连续批处理推理，多个并行 agent 共享一份 GPU 部署

## 适用场景

- 让 GitHub issue 直接流转为实现 PR 并保留人工审批环节
- 在内网集群中运行编码 agent 而不把代码发给外部 API
- 按小时扫描带 requirements 标签的 issue 自动拆解为任务 issue

## 场景标签

`编码 Agent` `推理引擎` · 领域:编码与开发

## 证据(README 行号)

> L4: GitHub events are received by Tekton Triggers, executed as Tekton pipelines, and handled by a
> L46: |**vLLM**|High-throughput inference with continuous batching, so parallel agents share one GPU deployment. It serve
> L49: |**Agent Sandbox and OpenShell**|Optional. Agent Sandbox is the Kubernetes API (`Sandbox`) for isolated, singleton 

## 星数曲线

```mermaid
xychart-beta
    title "piomin/ai-software-factory 星数(近 20 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-24", "2026-12-25", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 224 --> 358
    line [235, 238, 239, 240, 242, 276, 300, 302, 301, 304, 306, 307, 309, 310, 309, 310, 311, 312, 333, 347]
```

2026-12-03 235 → 2027-01-01 347（+112）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 low · 依据 README sha `a6916c3a6cfa` · [字段定义](../../DATASET.md)*
