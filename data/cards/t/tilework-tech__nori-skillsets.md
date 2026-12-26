# tilework-tech/nori-skillsets

⭐ 171 · TypeScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/tilework-tech/nori-skillsets) · [官网](https://www.npmjs.com/package/nori-skillsets) · 组织维护

**给 coding-agent 用户集中管理并分发 agent 技能集合的工具**

将 coding-agent 的技能、子代理与指令集中存放在一个 Git 仓库，通过 sks CLI 一条命令编译写入 Claude Code、Codex、Cursor 等多个 agent 的各自配置目录。layer 命令拉取指定 skillset 最新发布并写入各 agent 目录，status 查看已应用内容，unlayer 仅移除本工具写入的部分；init 可将项目既有 agent 配置捕获为 skillset。依赖 Git 与 Node 20.10+，提供 shell 脚本与 npm 全局两种安装方式，采用 Apache-2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个 Git 仓库集中管理技能、子代理与指令，一条命令分发到多个 agent
- layer/unlayer/status 命令实现应用、查看与按写入记录精确移除
- 支持 Claude Code、Codex、Cursor、Gemini CLI、GitHub Copilot 等多种 agent
- init 可将项目已有的 agent 配置捕获为 skillset

## 适用场景

- 团队把共享的 agent 技能和指令集中在一个仓库统一分发
- 在多个 coding-agent 之间同步同一套技能配置
- 从零整理或接管项目中已有的 agent 配置

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Keep your coding-agent skills, subagents, and instructions in one Git repository, and compile
> L4: them into Claude Code, Codex, Antigtavity, Cursor, and many other agents with one command.

## 星数曲线

```mermaid
xychart-beta
    title "tilework-tech/nori-skillsets 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 170 --> 172
    line [171, 171]
```

2026-11-27 171 → 2026-12-26 171（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `5fe27a883a0d` · [字段定义](../../DATASET.md)*
