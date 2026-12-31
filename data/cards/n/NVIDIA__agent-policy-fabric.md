# NVIDIA/agent-policy-fabric

⭐ 14 · Rust · Apache-2.0 · 推送 2026-11-25 · [GitHub](https://github.com/NVIDIA/agent-policy-fabric) · [官网](https://docs.nvidia.com/agent-policy-fabric) · 组织维护

**给企业 agentic 工作负载提供签名策略准入与逐请求执行管控**

APF 治理 agent 工作负载被允许执行的操作：策略一次编写并签名、与执行环境无关，在沙箱准入与每次出口请求时评估决策。机制上分为沙箱准入层（与 OpenShell 集成，注入编译后的 SandboxPolicy）与策略网关/Supervisor 中间件层（对每个 egress 请求评估并返回决策），热路径无需云端往返。由 NVIDIA 主导开发，遵循内部路线图，社区贡献可提交但接受取决于项目目标。文档托管于 docs.nvidia.com，采用 Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 签名策略在准入与每次请求时双层执行
- 与 OpenShell 沙箱运行时集成：注入 SandboxPolicy 并评估 egress 决策
- 策略编译、签名、分发、评估无需云端往返热路径
- 第三方 crate 许可副本与来源 SHA-256 记录（provenance.json）

## 适用场景

- 企业统一管控多个 agent 的工具调用权限
- 对 agent 的每次出口请求做策略评估与拦截
- 在沙箱运行环境中实施集中签名的沙箱策略

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: APF governs what agentic workloads are allowed to do. Policy is authored and signed once,
> L12: Every agent follows one governed path: admitted once under signed policy, then gated at every
> L23: - **Gateway interceptor** — at sandbox admission, injects the compiled `SandboxPolicy`

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/agent-policy-fabric 星数(近 5 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-13", "2026-12-19", "2026-12-31"]
    y-axis "stars" 10 --> 15
    line [11, 12, 13, 14, 14]
```

2026-12-01 11 → 2026-12-31 14（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `4d5b49ad64de` · [字段定义](../../DATASET.md)*
