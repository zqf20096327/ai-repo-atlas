# modu-ai/moai-adk

⭐ 1,278 · Rust · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/modu-ai/moai-adk) · [官网](https://adk.mo.ai.kr) · 组织维护 · 中文 README

**Claude Code 内的 agentic 开发工作流工具包**

以单个 Rust 二进制（moai）形式提供的开发工具包，在 Claude Code 内运行 read → plan → run → verify → audit → sync 的工作流，通过共享的 moai skill 加载。核心机制：本地卡片账本（moai card）作为工作状态、每个会话在独立 git worktree 中实施、写前检查写作用域、由未参与编写的另一会话独立评审，评审通过才落盘到本地集成分支。支持 z.ai GLM 密钥管理（key-set/key-use/key-list）与多语言会话。需用户自行安装 Claude Code 并接入账户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 moai skill 覆盖 read/plan/run/verify/audit/sync，托管端按需加载
- 独立评审机制：编写会话不评审自己的变更，需通过 verdict 才落地
- git worktree 并行会话隔离，写前检查写作用scope，卡片账本本地化
- GLM 密钥保险库：key-set/key-use 轮换、429 错误码自动处理

## 适用场景

- 在 Claude Code 中以卡片驱动方式跑通一个变更的完整生命周期
- 多个 agent 会话并行开发并安全合并到本地集成分支
- 接入 z.ai GLM 降低 Claude Code 使用成本并管理多密钥轮换

## 场景标签

`编码 Agent` `代码审查` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: MoAI ADK is an open-source development kit that runs one workflow (read → plan → run → verify → audit → sync) inside
> L101: - **One skill, one workflow.** A single `moai` skill covers read, plan, run, verify, audit and sync inside Claude 
> L117: |Host entry|`/moai <request>` in Claude Code; `moai glm` starts the same session on z.ai GLM|`/moai` commands in C

## 星数曲线

```mermaid
xychart-beta
    title "modu-ai/moai-adk 星数(近 15 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 1256 --> 1280
    line [1259, 1258, 1259, 1260, 1262, 1263, 1264, 1266, 1269, 1271, 1274, 1275, 1276, 1278, 1278]
```

2026-11-20 1,259 → 2026-12-19 1,278（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `08d1e69e69c4` · [字段定义](../../DATASET.md)*
