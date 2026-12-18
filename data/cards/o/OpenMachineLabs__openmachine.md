# OpenMachineLabs/openmachine

⭐ 58 · Go · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/OpenMachineLabs/openmachine) · [官网](https://openmachine.app/) · 组织维护 · 中文 README

**为多台机器上的 AI agent 提供本地共享记忆与技能**

OpenMachine 是面向 AI 编码/ML agent 的跨机器记忆与技能共享基础设施：每台机器运行 om 守护进程，组成私有网络，agent 可按名称（如 ssh gpu-01.om）互访；任一 agent 在任务中学到的内容写入共享记忆并可同步，有效做法沉淀为可分发到多机的技能。数据在机器间端到端加密直同步，声称不经云端。提供 macOS 应用与 Linux 安装脚本，含访问级别与命令/文件规则控制，Apache-2.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨机器共享记忆：任一 agent 的学习成果可供所有 agent 使用
- 有效做法沉淀为 skill，可分发到指定机器
- 私有网络内按名称互访机器（OM SSH）
- 读取/工作区/完全访问三级权限与命令、文件规则

## 适用场景

- 让编码 agent 在多台 GPU 机器上延续此前任务的学习成果
- 团队共享机器、技能与记忆并分配权限
- 保持工作数据本地、不经第三方云的 agent 协作

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: OpenMachine is one memory for all your AI agents.
> L20:  Works with Claude Code, Codex, Gemini CLI, GitHub Copilot, OpenCode and 9 more.
> L27: |**Memory**|Every job is remembered. What any agent learns on any machine, all your agents can use.|

## 星数曲线

```mermaid
xychart-beta
    title "OpenMachineLabs/openmachine 星数(近 7 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 51 --> 59
    line [52, 54, 55, 57, 58, 57, 58]
```

2026-12-10 52 → 2026-12-18 58（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `9804d26a918c` · [字段定义](../../DATASET.md)*
