# flowith-ai/canvas-cowork

⭐ 47 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/flowith-ai/canvas-cowork) · [官网](https://flowith.io/agent) · 组织维护

**让 Claude Code 等 agent 接入 Flowith 画布的插件、技能与 CLI**

本仓库提供将 Flowith 生成能力接入各类 agent 的工作组件：面向 Claude Code、Codex、Cursor、Antigravity、WorkBuddy、DeepSeek Harness 的托管 MCP 插件（每宿主一份）、canvas-cowork 技能，以及零依赖 CLI（Node 18+ 或 Bun）。接入后 agent 可在 Flowith 画布上生成图片、视频、文字、配音、音乐，调用画布编辑工具，结果以卡片形式落位，按手工卡片同等计费，超限时先询问。提供托管 MCP（OAuth 登录、本地不运行）与 Skill+CLI 两种路径。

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

- 六个宿主各配一份托管 MCP 插件，OAuth 单次授权，本地不运行
- 零依赖 CLI（Node 18+/Bun）作为无法接入远程 MCP 的宿主的回退
- 生成与编辑能力：图片/视频/文字/配音/音乐，含 upscale、relight、lip-sync、3D Director Stage
- 按宿主输出具体安装命令（如 claude plugin marketplace add）

## 适用场景

- 在 Claude Code 对话中让 agent 生成海报并放到 Flowith 画布
- 让 agent 批量生成多模型结果做对比
- 远程/SSH 环境下通过 CLI 登录保持 agent 可用

## 场景标签

`图像生成` `视频生成` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L18: This repository is how every agent gets it: the plugins for Flowith's hosted MCP server, one per host, the
> L66: - **Hosted MCP**, recommended: the plugin points your agent at `https://agent.flowith.io/mcp`, and you sign in with

## 星数曲线

```mermaid
xychart-beta
    title "flowith-ai/canvas-cowork 星数(近 8 点)"
    x-axis ["2026-11-28", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-25", "2026-12-27"]
    y-axis "stars" 40 --> 48
    line [41, 42, 43, 44, 45, 46, 47, 47]
```

2026-11-28 41 → 2026-12-27 47（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `28a744e68f92` · [字段定义](../../DATASET.md)*
