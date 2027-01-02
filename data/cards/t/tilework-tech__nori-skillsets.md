# tilework-tech/nori-skillsets

⭐ 172 · TypeScript · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/tilework-tech/nori-skillsets) · [官网](https://www.npmjs.com/package/nori-skillsets) · 组织维护

**用 Git 仓库统一管理编码 agent 技能并一键分发到多个工具**

将团队的 agent skills、subagents 和指令集中存放在一个 Git 仓库，通过 CLI 编译写入 Claude Code、Codex、Cursor 等多个编码 agent 的本地配置目录。核心机制是 layer 命令：拉取 skillset 的最新 release 并写入各 agent 自有文件夹，status 查看结果，unlayer 仅移除本工具写入的内容；sks init 可将项目已有配置捕获为 skillset。需要 Git 和 Node 20.10+，通过 curl 脚本或 npm 全局安装。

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

- 单一 Git 仓库管理 skills、subagents、指令并一键编译到多个 agent
- layer/status/unlayer 三个命令完成写入、查看与仅移除自身写入内容
- sks init 可捕获项目已有 agent 配置为 skillset
- 列出 Claude Code、Codex、Cursor、Gemini CLI 等多个支持的 agent

## 适用场景

- 团队共享统一的编码 agent 技能与指令配置
- 同一套 skillset 同时适配 Claude Code 和 Cursor 等多个工具
- 把项目里已有的 agent 配置收编进 Git 管理

## 场景标签

 · 领域:开发工具/Agent 配置管理

## 证据(README 行号)

> L3: Keep your coding-agent skills, subagents, and instructions in one Git repository, and compile
> L26: Run `layer` in your project folder. It fetches the latest release of `skillsets/team` and writes its skills, subage
> L33: ## Supported agents

## 星数曲线

```mermaid
xychart-beta
    title "tilework-tech/nori-skillsets 星数(近 3 点)"
    x-axis ["2026-12-04", "2027-01-01", "2027-01-02"]
    y-axis "stars" 170 --> 173
    line [171, 172, 172]
```

2026-12-04 171 → 2027-01-02 172（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `2b659982aa1b` · [字段定义](../../DATASET.md)*
