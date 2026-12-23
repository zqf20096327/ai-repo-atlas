# AnySwarm/anyswarm

⭐ 23 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/AnySwarm/anyswarm) · [官网](https://anyswarm.github.io/anyswarm/) · 组织维护 · 中文 README

**给开发者构建多智能体 Harness 的 TypeScript SDK 与 CLI**

AnySwarm 将智能体协作方式（Harness）与隔离运行时分离：用户用 TypeScript 编写 Harness，定义宿主治理的 Services、Agent Profile 与权限、编排与事件及独立验收检查；Runtime 负责 OpenSandbox 隔离执行、模型凭证的宿主侧管控、Service 桥接与 Stop→Export→Delete 清理。CLI 支持 spawn/send/inspect/close 等 run 操作，内置零依赖浏览器 Trace Viewer 查看时间线与模型交互，提供 Subagents/TaskPool/Substrate/AutoResearch 等编排模式，文档含中文版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Host-governed Services：JSON Schema 校验、per-profile ACL 与 caller 身份
- OpenSandbox 隔离执行，模型 API key 保留在宿主不注入容器
- 内置浏览器 Trace Viewer（anyswarm trace），分区归档+可回放 Service 状态
- 同一 Runtime 可切换 Subagents/TaskPool/Substrate/AutoResearch 编排契约

## 适用场景

- 让本地编码智能体以 swarm 方式并行审查、修复或对比同一 diff
- 用 SDK 编写两智能体协作的 Harness 并做字节级验收
- 在浏览器 Trace Viewer 中回放与诊断多智能体运行的停滞

## 场景标签

`多智能体` `Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Give your coding agent a swarm.
> L48: AnySwarm separates **how Agents collaborate (the Harness)** from **how Agents are isolated, supervised, and observe
> L55: - **OpenSandbox isolation, host-only keys** — Run `anyswarm setup` to prepare local Docker OpenSandbox (and scale t

## 星数曲线

```mermaid
xychart-beta
    title "AnySwarm/anyswarm 星数(近 3 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-23"]
    y-axis "stars" 16 --> 24
    line [17, 23, 23]
```

2026-12-09 17 → 2026-12-23 23（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `f14e02b15692` · [字段定义](../../DATASET.md)*
