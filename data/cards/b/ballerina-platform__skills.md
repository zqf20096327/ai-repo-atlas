# ballerina-platform/skills

⭐ 27 · JavaScript · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/ballerina-platform/skills) · 组织维护

**为 Ballerina 开发者的 AI 编码助手提供技能与插件**

面向 Ballerina 开发者的 Agent 技能与插件集合，包含 `.bal` 文件的语言服务器代码智能和 `ballerina` 技能，后者可在 AI 编码助手中编写集成与服务、从 Ballerina Central 发现库、构建/运行/测试项目。需 Ballerina 2201.12.0+ 与 Node.js 18+。提供三种安装通道：Claude Code 插件（含语言服务器与激活钩子）、GitHub Copilot 插件（VS Code/CLI），以及通过 npx skills 面向 Codex、Cursor、Gemini CLI 等其他 agent 的安装方式。0.6.0 移除了 `ballerina:library` agent 与 `get_library` MCP 工具。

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

- `.bal` 文件的语言服务器代码智能
- `ballerina` 技能支持写、构建、运行、测试项目并从 Ballerina Central 发现库
- 三种安装通道：Claude Code、GitHub Copilot、Open Agent Skills CLI
- 技能自动激活，也可通过 /ballerina 直接调用

## 适用场景

- 让 AI 助手编写 Ballerina HTTP 服务
- 通过 AI 助手构建运行 Ballerina 项目
- 在 AI 编码助手中修复 .bal 文件错误
- 让 AI 查找并接入 Ballerina 库

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Agent skills and plugins for Ballerina developers — language-server code intelligence for `.bal` files, and an AI co
> L43: ```bash
> L47: Pass `--agent <name>` to target a specific agent. This channel installs the `ballerina` skill only; the language se

## 星数曲线

```mermaid
xychart-beta
    title "ballerina-platform/skills 星数(近 3 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-12-19"]
    y-axis "stars" 26 --> 29
    line [28, 27, 27]
```

2026-11-20 28 → 2026-12-19 27（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `7552ce41ed13` · [字段定义](../../DATASET.md)*
