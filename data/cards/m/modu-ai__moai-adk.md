# modu-ai/moai-adk

⭐ 1,278 · Rust · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/modu-ai/moai-adk) · [官网](https://adk.mo.ai.kr) · 组织维护

**在 Claude Code 内跑计划→实现→验证→评审→落地流程的开发工具包**

以单个 Rust 二进制（moai）发布、Apache-2.0 许可的开发工具包：通过一个共享 moai 技能在 Claude Code 中运行 read→plan→run→verify→audit→sync 工作流，以本地卡片（moai card）为工作台账。写操作前检查写权限范围，非作者会话独立评审 head commit，仅通过验证的变更落地集成分支；支持 git worktree 并行会话。面向使用 Claude Code 的开发者，需自装 Claude Code 并接入 Claude 账户或 z.ai GLM。提供 macOS arm64、Linux x86_64、Windows x86_64 安装脚本；Intel macOS 与 Linux arm64 不支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单 moai 技能覆盖 read/plan/run/verify/audit/sync 全流程
- 非作者会话独立评审并记录 verdict，变更只落地一次
- git worktree 并行会话与写前权限检查
- moai key-set/key-use 管理 GLM 密钥轮换与 429 处理

## 适用场景

- 在 Claude Code 中把需求卡片跑完实现、验证与独立评审
- 多个并行会话在同一仓库协作且避免互相冲突
- 用 z.ai GLM 密钥池降低 Claude Code 使用成本

## 场景标签

`编码 Agent` `代码审查` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: MoAI ADK is an open-source development kit that runs one workflow (read → plan → run → verify → audit → sync) inside
> L19: MoAI chains plan → implement → real verification → independent review by another session → landing into one flow in
> L123: - Host: Claude Code, and z.ai GLM through the same launcher

## 星数曲线

```mermaid
xychart-beta
    title "modu-ai/moai-adk 星数(近 15 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 1253 --> 1278
    line [1255, 1257, 1259, 1258, 1259, 1260, 1262, 1263, 1264, 1266, 1269, 1271, 1274, 1275, 1276]
```

2026-11-18 1,255 → 2026-12-17 1,276（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `a4f03808c942` · [字段定义](../../DATASET.md)*
