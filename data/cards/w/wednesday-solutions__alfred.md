# wednesday-solutions/alfred

⭐ 192 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/wednesday-solutions/alfred) · [官网](https://www.wednesday.is/mcp/?utm_source=github&utm_medium=alfred-repo) · 组织维护

**给 Claude Code/Codex/Cursor 等编码 agent 提供 15 个免费工程技能**

Wednesday Solutions 开源的 MIT 许可技能（playbook）集合，共 15 个，分为代码审查、回归测试、旧代码改造三组，如 safe-to-merge、test-like-a-user、see-what-a-change-breaks 等。每个技能是 agent 启动前读取的文件，安装后可在 Claude Code、Codex、Cursor 等 60+ 编码 agent 中以斜杠命令调用。另提供免费 MCP 连接获取其余 176 个 playbook，以及一次性付费的 Alfred Pro（私有 pro 子模块）。商业宣传内容占篇幅较大，具体技能实现细节未在 README 展示。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 15 个 MIT 许可技能文件，兼容 Claude Code/Codex/Cursor 等 60+ agent
- 通过 MCP 服务器（wednesday.is/api/mcp）免费连接获取全部 191 个 playbook
- 提供 npm/npx、插件市场、shell 脚本三种安装方式
- open core：Pro 版本为一次性付费的私有子模块

## 适用场景

- 让编码 agent 在改动后自动做真实用户视角的端到端测试
- 合并 PR 前自动回应并修复审查意见
- 接手陌生代码库时先做影响面分析再改代码

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L11: Each playbook is a short file your agent reads before it starts, so it tests every change in your real app and chec
> L39: claude mcp add --transport http alfred https://www.wednesday.is/api/mcp

## 星数曲线

```mermaid
xychart-beta
    title "wednesday-solutions/alfred 星数(近 10 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-24", "2026-12-28", "2026-12-30"]
    y-axis "stars" 188 --> 193
    line [189, 191, 192, 191, 190, 191, 192, 191, 192, 192]
```

2026-12-03 189 → 2026-12-30 192（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `fad28a2eb8cf` · [字段定义](../../DATASET.md)*
