# a1st-dev/aix

⭐ 22 · TypeScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/a1st-dev/aix) · [官网](https://aix.a1st.dev) · 个人维护

**AI 编辑器配置的统一管理工具：一份 ai.json 管所有编辑器**

aix 提供 CLI 工具，将 skills、agents、prompts、rules、hooks、plugins 与 MCP 服务器配置集中到单个 ai.json 文件，再写入 claude-code、cursor、copilot 等 9 种支持的编辑器。支持从 GitHub/GitLab/npm/本地文件扩展配置、aix sync 在编辑器间迁移配置、可选 ai.lock.json 以 SHA-512 哈希检测配置漂移，变更文件自动备份到 ~/.aix/backups 并可回滚。通过 npm 全局安装，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 ai.json 管理 skills/agents/MCP/规则等配置，写入 9 种编辑器
- aix sync 经规范化桥接格式在编辑器间复制配置
- 可选 ai.lock.json 以 SHA-512/SHA-256 哈希检测配置漂移与篡改
- 文件变更自动备份并支持 aix backups restore 回滚

## 适用场景

- 团队统一维护并版本控制一份 AI 编辑器配置
- 在 Claude Code、Cursor 等编辑器之间迁移配置
- 从 GitHub/npm 拉取并合并团队标准配置

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L8: `aix` is like NPM + package.json for your AI agent editor configuration.
> L40: `aix` gives you one source of truth for your skills, agents, prompts, rules, hooks, plugins, marketplaces,

## 星数曲线

```mermaid
xychart-beta
    title "a1st-dev/aix 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 21 --> 23
    line [22, 22]
```

2026-11-27 22 → 2026-12-26 22（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `880bccfbafab` · [字段定义](../../DATASET.md)*
