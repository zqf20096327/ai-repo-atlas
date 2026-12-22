# jakubsuplicki/codument

⭐ 48 · TypeScript · Apache-2.0 · 推送 2026-12-13 · [GitHub](https://github.com/jakubsuplicki/codument) · [官网](https://www.npmjs.com/package/codument) · 个人维护

**为 AI 编码代理生成文档护栏文件包的 CLI 工具**

通过 npx 运行的轻量工具，向仓库写入五个文件：一页式 AGENTS.md 上下文模板（记录目录结构、校验命令、不变量与隐藏耦合）、供 Claude Code 读取的 CLAUDE.md，以及两个对抗式审查 agent（审查变更须附失败测试、攻击方案）和一个 /fill-page 技能，由 agent 读取代码、CI 配置、文档与 git 历史起草页面，推断内容标注 (inferred) 待确认。旧版本 0.21 的变更控制层已移除，现定位为生成 kit 而非强制门禁。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- npx codument init 写入五份文件，已有文件默认保留
- /fill-page 由 agent 起草上下文页，推断项需用户确认，二次运行只提议不改已确认行
- 两个对抗式审查 agent 在独立上下文运行，finding 须附失败测试才算成立
- update 命令仅替换 kit 自身文本，用户内容逐字节保留

## 适用场景

- 给编码 agent 补充代码本身读不出的项目上下文
- 在合并前对 agent 的变更做独立审查
- 维护包含决策记录与不变量的项目文档

## 场景标签

`编码 Agent` `代码生成` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: A small kit that makes a coding agent effective in your repository: one page of context it cannot get from the code,
> L14: |`CLAUDE.md`|One line importing `AGENTS.md`, so Claude Code reads it.|
> L60: In Claude Code they are picked up from `.claude/agents/` automatically. In another agent, point it at those two fil

## 星数曲线

```mermaid
xychart-beta
    title "jakubsuplicki/codument 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 47 --> 49
    line [48, 48]
```

2026-11-23 48 → 2026-12-22 48（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `914cdd7d1985` · [字段定义](../../DATASET.md)*
