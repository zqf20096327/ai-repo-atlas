# DocRoms/Kronn

⭐ 23 · Rust · AGPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/DocRoms/Kronn) · 个人维护 · 中文 README

**自托管控制平面：统一编排 AI 编码代理与确定性工作流**

自托管的控制平面，把 AI 代理、脚本和 API 集中在用户自己的电脑或服务器上运行。核心机制：房间内多代理协作，工作拆分到各自 git worktree 的 worker lane，按 Definition of Done 审查后整合为单个 PR；16 种步骤类型的工作流区分确定性步骤与代理步骤，仅在需要判断处调用模型；步骤影子在相同输入上并行对比不同代理/模型/提示版本；仓库审计生成 docs/ 树并带反幻觉守卫。前提是已有 CLI 代理、Ollama 或 LiteLLM 代理，自身不内置 LLM。AGPL-3.0，pre-1.0 次版本间存在破坏性变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 房间式多代理编排：git worktree 隔离的 worker lane 与 DoD 审查，整合为单 PR
- 16 种步骤类型的工作流引擎，确定性步骤不消耗 token
- 步骤影子对比不同代理/模型/提示版本，输出 token、成本、时长差异
- 仓库审计生成 AI 文档（16 步全量审计链），带反幻觉守卫

## 适用场景

- 在自有服务器上集中管理团队的多种 AI 编码代理
- 把票据→编码→测试→复核流程固化为可复用工作流
- 发布前用影子运行对比新提示或新模型的 token 消耗与产出
- 为仓库生成供代理查阅的 docs/ 文档树

## 场景标签

`编码 Agent` `工作流自动化` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L16: **Kronn brings your AI agents, scripts and APIs together on your own computer or server.** Run repeatable tasks wit
> L119: **Prerequisite:** at least one local CLI agent, Ollama, or an existing LiteLLM proxy. Kronn drives the runtime you

## 星数曲线

```mermaid
xychart-beta
    title "DocRoms/Kronn 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-09", "2026-12-12", "2026-12-26"]
    y-axis "stars" 19 --> 24
    line [20, 21, 22, 23, 23]
```

2026-11-27 20 → 2026-12-26 23（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `5ab86b2a1c05` · [字段定义](../../DATASET.md)*
