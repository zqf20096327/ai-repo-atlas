# OpenMachineLabs/openmachine

⭐ 60 · Go · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/OpenMachineLabs/openmachine) · [官网](https://openmachine.app/) · 组织维护 · 中文 README

**为开发者提供跨机器的 AI agent 记忆与技能共享基础设施**

以本地守护进程形式运行的基础设施：把用户的机器组成私有网络，agent 可按名称通过 OM SSH 访问各机器；任务记忆在各机器间点对点同步，学到的做法沉淀为技能并可分发到指定机器。支持设置只读/工作区/完全访问三种权限与命令、文件级规则，命令在本地执行、记忆本地保存。提供 macOS 下载包与 Linux 安装脚本，核心程序为 `om` CLI，代码以 Apache-2.0 开源。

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

- agent 记忆跨机器点对点同步，全部 agent 共享学习结果
- 技能一次添加、分发到多台机器
- 三种访问级别加命令/文件规则控制 agent 行为
- 支持 Claude Code、Codex、Gemini CLI、GitHub Copilot、OpenCode 等 agent

## 适用场景

- 让多个 agent 在多台机器上复用彼此积累的经验
- 团队共享机器、技能与记忆并按成员分配权限
- 限制 agent 对危险命令和敏感文件（.env、~/.ssh）的访问

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L20:  Works with Claude Code, Codex, Gemini CLI, GitHub Copilot, OpenCode and 10 more.
> L27: |**Memory**|Every job is remembered. What any agent learns on any machine, all your agents can use.|
> L73: |**Nothing runs in our cloud.** Every command runs on your own machine.|`access/`, `daemon/ssh.go`|

## 星数曲线

```mermaid
xychart-beta
    title "OpenMachineLabs/openmachine 星数(近 10 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-31", "2027-01-02"]
    y-axis "stars" 51 --> 61
    line [52, 54, 55, 57, 58, 57, 58, 59, 60, 60]
```

2026-12-10 52 → 2027-01-02 60（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `6cb912c3c095` · [字段定义](../../DATASET.md)*
