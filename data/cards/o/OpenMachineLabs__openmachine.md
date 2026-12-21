# OpenMachineLabs/openmachine

⭐ 58 · Go · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/OpenMachineLabs/openmachine) · [官网](https://openmachine.app/) · 组织维护 · 中文 README

**为多机 AI 编码 agent 提供本地共享记忆与技能的运行环境**

OpenMachine 将用户的多台机器组成私有网络，为 Claude Code、Codex、Gemini CLI 等 AI 编码工具提供统一记忆层：任一 agent 在任一机器上学到的内容可被其他 agent 复用，有效经验可固化为技能分发到指定机器。记忆在机器间端到端加密同步、不经厂商云端，仓库代码以 Apache-2.0 开源。提供 macOS 应用与 Linux 安装脚本，通过 `om` 命令管理记忆、SSH 访问、权限规则与日志。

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

- 跨机器、跨 agent 的共享记忆，支持同步开关与本地查看（om memory view/sync）
- 经验固化为技能，可分发到多台机器
- 机器间私有网络加密直连，声明不经云端
- 按机器设置 Read only/Workspace/Full access 三级权限与命令、文件规则

## 适用场景

- 让多个编码 agent 在多台 GPU 工作机上共享学习成果
- 团队共享机器、技能与记忆并控制访问范围
- 在本地私有部署下管理 agent 对各机器的访问权限

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: OpenMachine is one memory for all your AI agents.
> L20:  Works with Claude Code, Codex, Gemini CLI, GitHub Copilot, OpenCode and 9 more.
> L98: |`om`|`cmd/om`, `daemon/`, `headless/`|The program on each machine. Joins the private network, serves OM SSH, keeps

## 星数曲线

```mermaid
xychart-beta
    title "OpenMachineLabs/openmachine 星数(近 8 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21"]
    y-axis "stars" 51 --> 59
    line [52, 54, 55, 57, 58, 57, 58, 58]
```

2026-12-10 52 → 2026-12-21 58（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `c14142e657d9` · [字段定义](../../DATASET.md)*
