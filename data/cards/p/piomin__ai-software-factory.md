# piomin/ai-software-factory

⭐ 311 · Python · 推送 2026-12-17 · [GitHub](https://github.com/piomin/ai-software-factory) · 个人维护

**在 Kubernetes/OpenShift 上把 GitHub issue 自动转为 PR 的自托管工厂**

自托管的软件工厂：GitHub 事件（issue、评论、PR review）经 Tekton Triggers 触发流水线，由 OpenCode（或可选 Claude Code）编码代理实现并提交 PR，模型由集群内 GPU 节点上的 vLLM 提供，代码与 issue 文本不出集群。代理运行在 Agent Sandbox operator 创建的 OpenShell 沙箱 pod 中，通过声明式网络策略限制可访问主机。requirements issue 由每小时 CronJob 扫描并按依赖顺序拆解任务，合并的 PR 自动关闭对应任务。面向希望在自有集群运行自动化开发流水线的团队。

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

- 四条流水线：新 issue、@ai 评论、PR review 评论、requirements 定时扫描
- 编码代理可选 opencode（默认）或 claude-code，连接同一本地模型
- 每个代理运行在独立 OpenShell 沙箱 pod，网络策略限制可访问主机
- vLLM 提供吞吐推理与 OpenAI 兼容 API，多个代理共享一份 GPU 部署

## 适用场景

- 让集群内代理自动实现新 issue 并提交 PR 供人审批
- 在 PR review 中以评论方式要求代理修改代码
- 将 requirements issue 定时拆解为带依赖顺序的任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: A self-hosted "software factory" that turns GitHub issues and comments into pull requests.
> L30: The `agent` parameter of every pipeline chooses the coding agent: `opencode` (the default) or
> L46: |**vLLM**|High-throughput inference with continuous batching, so parallel agents share one GPU deployment. It serve

## 星数曲线

```mermaid
xychart-beta
    title "piomin/ai-software-factory 星数(近 23 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-24", "2026-12-25"]
    y-axis "stars" 201 --> 321
    line [211, 221, 223, 226, 228, 231, 235, 238, 239, 240, 242, 276, 300, 302, 301, 304, 306, 307, 309, 310, 309, 310, 311]
```

2026-11-26 211 → 2026-12-25 311（+100）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `1a076e02f1d6` · [字段定义](../../DATASET.md)*
