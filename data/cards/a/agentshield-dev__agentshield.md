# agentshield-dev/agentshield

⭐ 70 · Go · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/agentshield-dev/agentshield) · [官网](https://agent-shield.dev) · 组织维护

**为 Kubernetes/AWS 平台与安全工程师检测横向移动路径并给出待批准修复**

面向运行 Istio ambient、Cilium 或 agentgateway 的 Kubernetes（可含 AWS）环境：将工作负载、身份、网络策略与观测流量合成为统一图谱（存于 PostgreSQL），内置检测器识别新增暴露、策略变更、新 RBAC 绑定等风险，语言模型通过只读 MCP 工具调查信号且必须引用图谱真实证据才生成发现；修复建议需人工准备并批准后执行。确定性检测不调用模型，agentic 调查默认关闭；项目处于 pre-1.0，HTTP API 与 UI 无鉴权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 工作负载、身份、策略与流量的统一环境图谱（PostgreSQL 版本化存储）
- 模型调查仅接受引用图谱真实证据的结论，资源变更时自动失效
- 修复提议带人工批准门，发现可生成 NetworkPolicy/CiliumNetworkPolicy/Istio STRICT 修复
- 内置 6 个攻防成对的评估 campaign 与规则评分套件

## 适用场景

- 检测集群内被攻陷服务向密钥管理器/工作区密钥的横向访问
- 在策略变更合并前判断是否打开新攻击路径并给出证据
- 对 ECS untrusted-code 工作负载预览并执行 Nitro 隔离沙箱迁移
- 为新增 Deployment 自动起草检测规则（影子模式人工批准）

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L8: Agentshield finds evidence-backed lateral-movement paths and risky security changes in Kubernetes environments that 
> L51: - **Detects risky changes.** Built-in detectors look for new exposure, lost governance, changed policy, new RBAC bi
> L81: Deterministic detection always runs and never calls a model. Resource rule authoring is enabled by

## 星数曲线

```mermaid
xychart-beta
    title "agentshield-dev/agentshield 星数(近 5 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-27", "2026-12-04", "2026-12-23"]
    y-axis "stars" 65 --> 71
    line [66, 68, 69, 70, 70]
```

2026-11-24 66 → 2026-12-23 70（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `98cd2e6f6f0f` · [字段定义](../../DATASET.md)*
