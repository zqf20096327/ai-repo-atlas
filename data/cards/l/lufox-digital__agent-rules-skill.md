# lufox-digital/agent-rules-skill

⭐ 96 · Shell · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/lufox-digital/agent-rules-skill) · 组织维护

**为 AI 编码代理生成并维护 AGENTS.md 规范文件的 Claude 技能**

以 Agent Skills 格式打包的技能，依据 agents.md 规范为项目生成与更新 AGENTS.md 上下文文件。触发词激活后，可从 Makefile、package.json、composer.json、go.mod 自动提取命令，按语言模板（Go/PHP/TypeScript/Python/混合项目）生成约 30 行的根文件与按子系统拆分的作用域文件，支持幂等更新与时间戳管理头。安装途径包括 Claude Code 插件市场、skills 目录 git clone、npx、Composer、npm 与发布包下载，兼容 Claude Code、Cursor、GitHub Copilot 等 skills 兼容代理。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按 agents.md 规范生成与幂等更新 AGENTS.md 根文件与子系统作用域文件
- 自动从 Makefile/package.json/composer.json/go.mod 提取命令
- Go/PHP/TypeScript/Python/混合项目的多语言模板与框架检测
- 支持 Claude Code、Cursor、GitHub Copilot 等 skills 兼容代理安装

## 适用场景

- 为新项目生成供 AI 编码代理读取的项目上下文文件
- 按 backend/frontend 等子系统拆分维护多份作用域 AGENTS.md
- 在多种 AI 编码工具间复用同一套 agent 规则文件

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L3: Lufox AI skill for generating and maintaining AGENTS.md files following the agents.md specification.
> L13: 2. **Agent Skills** - How this skill is packaged and distributed. A portable format for procedural knowledge that w

## 星数曲线

```mermaid
xychart-beta
    title "lufox-digital/agent-rules-skill 星数(近 4 点)"
    x-axis ["2026-12-05", "2026-12-12", "2026-12-25", "2026-12-29"]
    y-axis "stars" 93 --> 97
    line [94, 95, 96, 96]
```

2026-12-05 94 → 2026-12-29 96（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `bbced1cfd388` · [字段定义](../../DATASET.md)*
