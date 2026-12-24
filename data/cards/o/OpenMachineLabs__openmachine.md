# OpenMachineLabs/openmachine

⭐ 59 · Go · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/OpenMachineLabs/openmachine) · [官网](https://openmachine.app/) · 组织维护 · 中文 README

**让 AI 编码 agent 在多台机器间共享记忆与技能的基础设施**

在用户自己的机器上运行（`om` 守护进程），把多台设备组成私有网络，记录 agent（Claude Code、Codex、Gemini CLI 等）执行任务时学到的内容，形成可跨机器、跨 agent 复用的记忆与技能；提供 SSH 按名访问机器、访问权限分级（只读/工作区/完全）、命令与文件规则拦截、日志签名记录。安装通过 macOS 应用或 Linux 安装脚本；数据在机器间端到端加密同步，云端不运行命令。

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

- 跨 agent、跨机器共享的记忆与技能沉淀
- 按名 SSH 访问私有网络中的机器（ssh gpu-01.om）
- 三级访问权限与内置命令/文件安全规则
- 记忆本地存储、机器间直接同步，仓库代码可核验

## 适用场景

- 让多台 GPU 机器上的编码 agent 复用此前任务的经验
- 团队共享机器、技能与记忆并控制成员访问
- 在保持数据不出本机的前提下管理多个 agent

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L20:  Works with Claude Code, Codex, Gemini CLI, GitHub Copilot, OpenCode and 9 more.
> L27: |**Memory**|Every job is remembered. What any agent learns on any machine, all your agents can use.|
> L98: |`om`|`cmd/om`, `daemon/`, `headless/`|The program on each machine. Joins the private network, serves OM SSH, keeps

## 星数曲线

```mermaid
xychart-beta
    title "OpenMachineLabs/openmachine 星数(近 9 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-24"]
    y-axis "stars" 51 --> 60
    line [52, 54, 55, 57, 58, 57, 58, 59, 59]
```

2026-12-10 52 → 2026-12-24 59（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `e28582f8c132` · [字段定义](../../DATASET.md)*
