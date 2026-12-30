# tilework-tech/nori-skillsets

⭐ 171 · TypeScript · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/tilework-tech/nori-skillsets) · [官网](https://www.npmjs.com/package/nori-skillsets) · 组织维护

**把编码 agent 技能统一 Git 管理并编译到各 agent 的工具**

将团队的 coding-agent 技能、子代理与指令集中存放在一个 Git 仓库，通过 sks CLI 一条命令把它们写入 Claude Code、Codex、Cursor 等多个 agent 的各自配置目录；支持分层应用、状态查看与按记录回滚（unlayer），还能用 sks init 将项目中已有的 agent 配置收编为 skillset。要求 Git 与 Node 20.10+，提供 shell 脚本与 npm 两种安装方式，Apache-2.0 许可。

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

- 技能/子代理/指令集中在一个 Git 仓库管理
- 一条命令写入多个 agent 各自的配置目录
- unlayer 只移除本工具写入的内容
- 支持从现有 agent 配置反向收编为 skillset

## 适用场景

- 团队在多个编码 agent 间统一分发技能与指令
- 用 Git 版本化管理 agent 配置并按 release 分发
- 把已有项目里的 agent 配置迁移进统一仓库

## 场景标签

`编码 Agent` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: Keep your coding-agent skills, subagents, and instructions in one Git repository, and compile
> L33: ## Supported agents

## 星数曲线

```mermaid
xychart-beta
    title "tilework-tech/nori-skillsets 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-30"]
    y-axis "stars" 170 --> 172
    line [171, 171]
```

2026-12-01 171 → 2026-12-30 171（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `f73612e810cf` · [字段定义](../../DATASET.md)*
