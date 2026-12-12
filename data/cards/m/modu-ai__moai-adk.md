# modu-ai/moai-adk

⭐ 1,269 · Go · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/modu-ai/moai-adk) · [官网](https://adk.mo.ai.kr) · 组织维护 · 中文 README

**为 Claude Code 提供计划-验证-同步工作流的开发套件**

MoAI ADK 是运行在 Claude Code 之内的开源开发套件（当前发布版为 Go 3.x，Rust v4 尚未发布首个版本），提供 read→plan→run→verify→audit→sync 的单一工作流，以本地卡片（moai card）作为工作台账。机制上：每张卡片由一个会话在独立 worktree 中实现，写操作前检查写范围；由未参与编写的另一个会话独立评审；`moai check affected` 只跑受影响的检查并记录每条命令与退出码。支持通过 z.ai GLM 降低调用成本，提供密钥保管与轮换。安装脚本覆盖 macOS arm64、Linux x86_64、Windows x86_64。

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

- 单命令 moai 技能覆盖 read/plan/run/verify/audit/sync 六阶段
- 独立评审机制：编写会话不评审自己的改动，通过才落地
- z.ai GLM 密钥保管、轮换（key-set/key-use/key-which）与 429 处理
- 写操作成对提供 -plan 预览与 -apply 执行，附恢复命令

## 适用场景

- 在 Claude Code 中按卡片流转管理并行 AI 编码会话
- 避免作者自审：让另一个会话评审改动后再合并
- 用 GLM 密钥轮换控制多会话的模型调用成本

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: MoAI ADK is an open-source development kit that runs one workflow (read → plan → run → verify → audit → sync) inside
> L17: MoAI chains plan → implement → real verification → independent review by another session → landing into one flow in

## 星数曲线

```mermaid
xychart-beta
    title "modu-ai/moai-adk 星数(近 12 点)"
    x-axis ["2026-11-13", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 1254 --> 1270
    line [1255, 1257, 1259, 1258, 1259, 1260, 1262, 1263, 1264, 1266, 1269, 1269]
```

2026-11-13 1,255 → 2026-12-12 1,269（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `10297fd41717` · [字段定义](../../DATASET.md)*
