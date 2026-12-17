# piomin/ai-software-factory

⭐ 307 · Python · 推送 2026-12-07 · [GitHub](https://github.com/piomin/ai-software-factory) · 个人维护

**在 Kubernetes/OpenShift 上把 GitHub issue 转为 PR 的自托管 AI 软件工厂**

自托管的软件工厂参考实现：GitHub 的 issue、评论与 PR 审查事件经 Tekton Triggers 触发流水线，由编码 agent（默认 OpenCode，可选 Claude Code）在 Agent Sandbox 沙箱 pod 中运行，调用同集群内 vLLM 服务的开放模型（Qwen），产出计划评论、分支与拉取请求，经人工批准后自动合并并闭环 issue。代码与 issue 文本不出集群。按场景提供四条流水线、需求扫描 CronJob（同时最多 3 个开放任务），安装需要 OpenShift 集群、GPU 节点、多个 Operator 与 GitHub App 配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- GitHub issue/评论/审查事件自动生成 PR 的四条 Tekton 流水线
- agent 在 Agent Sandbox/OpenShell 沙箱 pod 中运行，带网络白名单策略
- vLLM 集群内推理（OpenAI 兼容 API、连续批处理、张量并行）
- agent 经流水线参数切换 opencode 或 claude-code

## 适用场景

- 在私有集群中让 AI 处理新 issue 并自动开 PR
- 用 requirements 标签让需求扫描自动拆解为按依赖排序的任务 issue
- 通过 @ai 评论驱动机器人修改 PR 代码或答疑

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: A self-hosted "software factory" that turns GitHub issues and comments into pull requests.
> L25: |`issue-agent`|a new issue (`issues` / `opened`)|Posts a checklist plan as an issue comment, implements the issue o
> L46: |**vLLM**|High-throughput inference with continuous batching, so parallel agents share one GPU deployment. It serve

## 星数曲线

```mermaid
xychart-beta
    title "piomin/ai-software-factory 星数(近 18 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17"]
    y-axis "stars" 202 --> 316
    line [211, 221, 223, 226, 228, 231, 235, 238, 239, 240, 242, 276, 300, 302, 301, 304, 306, 307]
```

2026-11-26 211 → 2026-12-17 307（+96）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `37267086cb9f` · [字段定义](../../DATASET.md)*
