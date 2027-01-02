# shashankshashank4023-cmyk/vexor-ai

⭐ 7 · Java · MIT · 推送 2026-12-04 · [GitHub](https://github.com/shashankshashank4023-cmyk/vexor-ai) · [官网](https://vexor-ui.vercel.app/) · 个人维护

**给 PR 做安全/性能/架构自动评审的平台**

事件驱动的 Pull Request 安全与架构评审平台，GitHub Webhook 触发后经 HMAC 校验、去重与事务性 Outbox 入队。评审链路混合确定性静态分析（Shannon 熵 + 正则扫描、AST 上下文映射）与 pgvector RAG 检索及 Spring AI Critic 二次校验（置信度 <0.85 触发）。提供基于 Java 21 虚拟线程的调度、Redis Lua 分布式限流、强制推送 fencing，以及 React/TypeScript 工作台，支持 SSE 实时遥测与 git apply 补丁模拟，并有 JWT RBAC 与职责分离控制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 静态分析 + pgvector RAG + Critic Loop 混合评审流水线
- GitHub Webhook 接入，HMAC 校验、去重与事务性 Outbox 持久化
- React 18 + TypeScript 工作台，SSE 实时遥测与补丁 Fix Simulator
- JWT RBAC 三角色（ADMIN/SECURITY_REVIEWER/DEVELOPER）与审计触发器

## 适用场景

- 对 GitHub 仓库的 Pull Request 自动执行安全与架构评审
- 安全审查员在控制台中复核并覆盖评审结果
- 开发者在合并前模拟补丁并实时查看风险分数变化

## 场景标签

`代码审查` `RAG` · 领域:编码与开发

## 证据(README 行号)

> L10: **Vexor AI** is an event-driven, fault-tolerant pull request security and architecture review platform. It pairs a 
> L33: |**Hybrid Static + Critic Loop**|Filters lockfiles/docs, maps added lines to enclosing `Class#method` AST context, 

## 星数曲线

```mermaid
xychart-beta
    title "shashankshashank4023-cmyk/vexor-ai 星数(近 4 点)"
    x-axis ["2026-12-16", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 4 --> 8
    line [5, 6, 7, 7]
```

2026-12-16 5 → 2027-01-02 7（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `8366871a9196` · [字段定义](../../DATASET.md)*
