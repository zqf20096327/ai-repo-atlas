# OpenMachineLabs/openmachine

⭐ 58 · Go · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/OpenMachineLabs/openmachine) · [官网](https://openmachine.app/) · 组织维护 · 中文 README

**为多台机器上的 AI agent 提供完全本地共享记忆的基础设施**

OpenMachine 将用户的全部机器组成私有网络，为运行其上的编码/ML agent 提供统一记忆层：任一 agent 在任一机器学到的内容可被其他 agent 复用，有效经验可固化为 skill 分发到指定机器。由 om 守护程序实现，支持 ssh 按名访问远程机器、端到端加密同步、按机器设置 agent 访问级别（只读/工作区/完全）与命令/文件规则。数据仅在机器间同步，不经过厂商云。Mac 提供应用，Linux 用脚本安装。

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

- 跨机器、跨 agent 的共享记忆，完全本地同步
- 有效经验可固化为 skill 并分发到所选机器
- 按机器的 agent 访问级别与命令/文件安全规则
- 私有网络中按名 ssh 访问机器（如 gpu-01.om）

## 适用场景

- 让编码 agent 在多台 GPU 机器间复用学习成果
- 团队共享机器、技能与记忆并控制访问权限
- 在本地保存 agent 记忆而不上传云端

## 场景标签

`Agent 记忆` `编码 Agent` · 领域:Agent 开发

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `68f0eac469cf` · [字段定义](../../DATASET.md)*
