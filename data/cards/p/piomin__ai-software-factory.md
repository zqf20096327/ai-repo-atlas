# piomin/ai-software-factory

⭐ 347 · Python · 推送 2026-12-30 · [GitHub](https://github.com/piomin/ai-software-factory) · 个人维护

**在 Kubernetes/OpenShift 上把 GitHub issue 自动变为 PR 的流水线工厂**

自托管软件工厂：GitHub issue、评论与 PR review 事件经 Tekton Triggers 触发流水线，由编码 agent（默认 OpenCode，可选 Claude Code）在沙箱 pod 中实现改动并开 PR，人工批准后自动合并并关闭任务 issue。模型由集群内 vLLM 在 GPU 节点上提供 OpenAI 兼容 API，代码与 issue 文本不出集群。带 requirements 标签的 issue 由每小时 CronJob 拆解为按依赖排序的任务（最多 3 个并行）。安装依赖 OpenShift 集群、GPU 节点与多个 Operator。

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

- 四条流水线：issue 计划与实现、@ai 指令、PR review 改动、requirements 自动拆解
- agent 强制运行于 OpenShell 沙箱 pod，网络策略仅放行模型、包仓库与评论端点
- vLLM 提供连续批处理推理与工具调用，模型可通过一项配置切换
- GitHub App 短期安装令牌鉴权，触发器仅接受 OWNER/MEMBER/COLLABORATOR 事件

## 适用场景

- 让团队在自建集群里用开源模型自动处理 issue 到 PR 的流程
- 要求代码不出内网的数据敏感仓库自动化
- 把标了 requirements 的需求 issue 自动拆解为任务并逐个实现

## 场景标签

`代码审查` `编码 Agent` `推理引擎` · 领域:编码与开发

## 证据(README 行号)

> L3: A self-hosted "software factory" that turns GitHub issues and comments into pull requests.
> L30: The `agent` parameter of every pipeline chooses the coding agent: `opencode` (the default) or
> L46: |**vLLM**|High-throughput inference with continuous batching, so parallel agents share one GPU deployment. It serve

## 星数曲线

```mermaid
xychart-beta
    title "piomin/ai-software-factory 星数(近 20 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-24", "2026-12-25", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 228 --> 357
    line [238, 239, 240, 242, 276, 300, 302, 301, 304, 306, 307, 309, 310, 309, 310, 311, 312, 333, 347, 347]
```

2026-12-04 238 → 2027-01-02 347（+109）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `a66c2b28109f` · [字段定义](../../DATASET.md)*
