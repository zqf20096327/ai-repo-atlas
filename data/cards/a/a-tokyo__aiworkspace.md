# a-tokyo/aiworkspace

⭐ 23 · JavaScript · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/a-tokyo/aiworkspace) · 个人维护

**跨多仓库工作区统一管理 AI 编码工具技能与配置**

以一个 workspace/ 仓库作为 AI 配置的唯一来源：npm install 时把 root-config/ 下的指令、规则、MCP 服务器镜像/软链接到 Cursor、Claude Code、Codex、Antigravity、VS Code Copilot 等工具的配置路径，并安装 git hook 保持同步。技能从注册表安装并记录在 skills-lock.json，支持最近优先的知识层级与嵌套工作区边界处理；MCP 密钥经 .env.local 管理。需要 Node.js >= 18 与 Git。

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

- 一份 .agents/mcp.json 同步生成多编辑器 MCP 配置（symlink/twin）
- skills:add 从注册表安装技能，skills-lock.json 锁定来源与哈希
- nearest-wins 知识层级：工作区级与项目级配置就近生效
- 嵌套工作区作为边界跳过，支持多团队分层管理

## 适用场景

- 团队统一维护 Cursor 规则与 Claude Code 技能，避免成员间配置漂移
- 让 Agent 在多仓库中共享 API 约定与 MCP 工具
- 为工作区统一接入 context7 等 MCP 服务器并管理密钥

## 场景标签

 · 领域:开发者工具/AI 编码工作流

## 证据(README 行号)

> L3: Manage shared AI agent skills, configs, and automation across multi-repo workspaces. Works with Cursor, Claude Code,
> L13: **The solution**: A single `workspace/` repo that acts as the canonical source. Running `npm install` mirrors confi

## 星数曲线

```mermaid
xychart-beta
    title "a-tokyo/aiworkspace 星数(近 2 点)"
    x-axis ["2026-11-21", "2026-12-20"]
    y-axis "stars" 22 --> 24
    line [23, 23]
```

2026-11-21 23 → 2026-12-20 23（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `af4eb0bfa22d` · [字段定义](../../DATASET.md)*
