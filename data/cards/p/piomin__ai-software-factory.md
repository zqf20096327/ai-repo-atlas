# piomin/ai-software-factory

⭐ 242 · Python · 推送 2026-12-06 · [GitHub](https://github.com/piomin/ai-software-factory) · 个人维护

**在 K8s/OpenShift 上把 GitHub issue 自动转成 PR 的自托管 AI 软件工厂**

自托管的软件工厂：GitHub issue 与评论经 Tekton Triggers 接收，以 Tekton pipeline 执行，由编码 agent（默认 OpenCode，可选 Claude Code）调用集群内 vLLM 服务的开放模型（Qwen）完成任务，输出计划评论、分支、PR 与摘要，PR 需人工批准后自动合并。四种流水线分别响应新 issue、@ai 评论、PR 评审和每小时 requirements 扫描（一次最多 3 个开放任务）。agent 始终运行在 Agent Sandbox operator 创建的 OpenShell 沙箱 pod 中，网络策略限制可访问主机。模型部署请求 2 GPU、180 GiB 内存，检查点为 NVFP4 量化。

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

- GitHub 事件驱动的 4 条 Tekton 流水线：新 issue、@ai 评论、PR 评审、requirements 定时扫描
- agent 参数可切换编码 agent：OpenCode（默认）或 Claude Code，共用同一本地模型
- OpenShell 沙箱 pod + 网络策略限制 agent 可达主机，代码不出集群
- vLLM 提供 OpenAI 兼容 API，支持工具调用与张量并行，模型可经一处配置更换

## 适用场景

- 让团队仓库的 issue 自动生成实现与 PR，人工批准后合并
- 通过 @ai 评论向 agent 下达问答或修改指令
- 按 requirements issue 自动拆解出按依赖排序的任务 issue

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: A self-hosted "software factory" that turns GitHub issues and comments into pull requests.
> L46: |**vLLM**|High-throughput inference with continuous batching, so parallel agents share one GPU deployment. It serve
> L48: |**OpenCode**|Open-source coding agent that works with any OpenAI-compatible endpoint, so it does not tie the facto

## 星数曲线

```mermaid
xychart-beta
    title "piomin/ai-software-factory 星数(近 12 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 208 --> 245
    line [211, 221, 223, 226, 228, 231, 235, 238, 239, 240, 242, 242]
```

2026-11-26 211 → 2026-12-08 242（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 low · 依据 README sha `33f56939a2cb` · [字段定义](../../DATASET.md)*
