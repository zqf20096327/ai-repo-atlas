# kprompt/kprompt

⭐ 51 · Go · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/kprompt/kprompt) · [官网](https://kprompt.ai) · 组织维护

**K8s AI 运维 CLI：自然语言生成可审批的集群操作计划**

面向 Kubernetes 运维的 Go 语言 CLI，将自然语言请求转换为带操作、diff、风险与影响范围的类型化 PlanResult，默认仅生成计划，变更操作需经 y/N 或 --approve 审批后执行，抹除类指令被硬拒绝。LLM 由用户自备（BYOK）：支持本地 Ollama 或 13 家云端密钥，不代售 API key、不上传集群凭证。内置 investigate/why/timeline/impact 等根因分析命令、可选 propose-only 观察代理，提供 Helm、Prometheus、OpenTelemetry、Grafana、Argo、GitHub GitOps 集成，支持 CI 的 JSON 输出与 MCP 只读接入。README 标注为实验性软件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 自然语言→类型化计划（actions/diff/risk/blast radius），审批后才执行
- 抹除类意图硬拒绝，组织策略只能收紧不能放宽
- 13 家 LLM 提供方含本地 Ollama（$0），BYOK 不加价
- CI 原生：--output json 输出版本化 PlanResult 供 jq 门禁

## 适用场景

- 用自然语言查询和变更 Kubernetes 集群资源
- rollout 失败后的根因调查与影响分析
- 在 CI/GitOps 流程中做计划级安全门禁
- 本地零成本试用：kind 集群 + Ollama 跑通完整循环

## 场景标签

 · 领域:DevOps/云原生运维

## 证据(README 行号)

> L17: kprompt turns natural language into **reviewable Kubernetes actions**. Every mutation becomes a typed **plan** — ac
> L84: kprompt is an **AI Runtime for Kubernetes** — not a ChatGPT wrapper or free-form `kubectl` chat. It shares the natu

## 星数曲线

```mermaid
xychart-beta
    title "kprompt/kprompt 星数(近 6 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-11-27", "2026-11-28", "2026-12-04", "2026-12-05"]
    y-axis "stars" 42 --> 52
    line [43, 44, 46, 50, 51, 51]
```

2026-11-02 43 → 2026-12-05 51（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `0fc90e8d549c` · [字段定义](../../DATASET.md)*
