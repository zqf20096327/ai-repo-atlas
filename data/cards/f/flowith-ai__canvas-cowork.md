# flowith-ai/canvas-cowork

⭐ 46 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/flowith-ai/canvas-cowork) · [官网](https://flowith.io/agent) · 组织维护

**把 Flowith 画布接入各类编码 agent 的插件、技能与 CLI**

该仓库提供将 Flowith 画布（图片、视频、语音、音乐生成与画布编辑）接入 AI agent 的三件套：面向各宿主（Claude Code、Codex、Cursor、Antigravity、WorkBuddy、DeepSeek Harness）的托管 MCP 插件、一份 agent 技能文件，以及零依赖的 Node CLI。安装通过一行提示或 npx 包完成，宿主自动读取 INSTALL.md 配置。接入方式两种：托管 MCP（OAuth 登录，本机不运行组件）或技能+CLI 兜底。生成结果以卡片形式落在用户画布上，计费与手动使用相同，登录凭据存于本机文件。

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

- 为 6 种 agent 宿主提供托管 MCP 插件与一键安装指令
- 托管 MCP（OAuth）与零依赖 CLI（Node 18+/Bun）双接入路径
- agent 生成内容以卡片形式出现在画布，计费与手动一致
- 仅联系 flowith.io 系服务，无遥测

## 适用场景

- 让编码 agent 在对话中直接生成图片、视频、配音与音乐
- 在 Flowith 画布上由 agent 整理、编辑生成结果
- 远程/无显示环境的 agent 通过 CLI 登录使用 Flowith

## 场景标签

`图像生成` `视频生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L18: This repository is how every agent gets it: the plugins for Flowith's hosted MCP server, one per host, the
> L66: - **Hosted MCP**, recommended: the plugin points your agent at `https://agent.flowith.io/mcp`, and you sign in with
> L68: - **Skill + CLI**, for hosts that can't add a remote MCP server: the skill drives a zero-dependency CLI on Node 18+

## 星数曲线

```mermaid
xychart-beta
    title "flowith-ai/canvas-cowork 星数(近 7 点)"
    x-axis ["2026-11-18", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 40 --> 47
    line [41, 42, 43, 44, 45, 46, 46]
```

2026-11-18 41 → 2026-12-17 46（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `52211d69f76a` · [字段定义](../../DATASET.md)*
