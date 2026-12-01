# ThirdKeyAI/Symbiont

⭐ 58 · Rust · Apache-2.0 · 推送 2026-11-27 · [GitHub](https://github.com/ThirdKeyAI/Symbiont) · [官网](https://docs.symbiont.dev) · 组织维护 · 中文 README

**面向团队的策略治理型 agent 运行时：受控执行可审计**

Rust 编写的 agent 运行时，在策略、身份与审计控制下执行 AI agent 与工具调用。机制包括：Cedar 策略引擎（fail-closed）判定每次工具调用、SchemaPin 验证 MCP 工具、AgentPin ES256 agent 身份、Docker/gVisor/Firecracker/Landlock 沙箱隔离、哈希链 Ed25519 签名的防篡改审计日志、敏感操作的人工审批门。作为 OATS 规范的参考实现。提供 CLI（symbi）与 Docker 镜像；策略评估与工具契约校验可离线运行，无需 API key；项目标注仍在开发中，部分路径尚未完成迁移。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Cedar 策略门对每次工具调用做 fail-closed 判定
- SchemaPin 加密验证 MCP 工具、AgentPin ES256 agent 身份
- Docker/gVisor/Firecracker/Landlock 多种沙箱隔离
- 哈希链 Ed25519 签名的防篡改审计日志

## 适用场景

- 在合规要求下运行有权限调用工具的 agent
- 对 agent 的每次决策保留可验证的审计记录
- 用本地模型离线演示策略拒绝行为

## 场景标签

`Agent 框架` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L18: **Policy-governed agent runtime for production.**
> L25: Symbiont is a Rust-native runtime for executing AI agents and tools under explicit policy, identity, and audit cont
> L38: Most agent frameworks focus on orchestration. Symbiont focuses on what happens when agents need to run in real envi

## 星数曲线

```mermaid
xychart-beta
    title "ThirdKeyAI/Symbiont 星数(近 5 点)"
    x-axis ["2026-10-29", "2026-11-01", "2026-11-06", "2026-11-08", "2026-12-01"]
    y-axis "stars" 55 --> 59
    line [56, 57, 56, 58, 58]
```

2026-10-29 56 → 2026-12-01 58（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `7808811f462e` · [字段定义](../../DATASET.md)*
