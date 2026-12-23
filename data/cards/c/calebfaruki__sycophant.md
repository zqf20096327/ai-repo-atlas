# calebfaruki/sycophant

⭐ 19 · Rust · AGPL-3.0 · 推送 2026-11-30 · [GitHub](https://github.com/calebfaruki/sycophant) · 个人维护

**自托管运行的自主 AI agent 零信任隔离框架**

Sycophant 将自主 AI agent 托管在遵循最小权限、零知识与纵深防御原则的 Kubernetes 集群中，默认把 agent 产出视为对抗性内容。核心机制包括：gVisor 沙箱运行工具代码、Cilium 默认拒绝出口并按域名白名单放行、Kyverno 自动生成并锁定租户 RBAC、凭证只存在于工具 Job 中且输出中被替换为脱敏标记。提供 sycoadm CLI（本地 k3d 快速搭建）与 Helm chart 两种安装路径，支持公网 ingress 发布。项目处于 0.1.0 预发布阶段，含 Chainsaw 集成测试验证隔离规则。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每租户独立 namespace、网络、存储与身份，租户间无路由
- 工具调用在 gVisor 沙箱 Job 中执行，凭证不经过 agent
- Cilium 默认拒绝出口，按声明的域名白名单放行
- Chainsaw 集成测试在真实集群上验证拒绝规则

## 适用场景

- 在自控基础设施上自托管运行自主 agent
- 隔离不受信任的 agent 工具调用与模型输出
- 多租户环境下部署相互隔离的 agent 实例

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3:  The zero-trust framework for autonomous AI agents.
> L11: Sycophant hosts autonomous AI agents in a Kubernetes cluster built on least privilege, zero knowledge and defense i
> L75:  Authenticated people and channels (person or channel tokens) reach a per-agent harness through the relay-controlle

## 星数曲线

```mermaid
xychart-beta
    title "calebfaruki/sycophant 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-22", "2026-12-23"]
    y-axis "stars" 17 --> 20
    line [18, 19, 19]
```

2026-11-24 18 → 2026-12-23 19（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `990b9c25b4b1` · [字段定义](../../DATASET.md)*
