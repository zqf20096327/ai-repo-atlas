# flowith-ai/canvas-cowork

⭐ 41 · TypeScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/flowith-ai/canvas-cowork) · [官网](https://flowith.io/agent) · 组织维护

**让各类编码 Agent 接入 Flowith 画布生成图片/音频/3D 的插件与 CLI**

为 Agent 提供 Flowith 创作画布接入的仓库：包含面向各宿主（Claude Code、Codex、Cursor、Antigravity、WorkBuddy、DeepSeek Harness）的托管 MCP 插件、一个 skill，以及零依赖 CLI。Agent 经此可生成图片、视频、文本、配音、音乐，使用画布的编辑工具（扩图、重打光、唇同步、3D 导演舞台等）并整理画布卡片。计费与手工制卡一致，超限需用户确认；接入方式为 OAuth 托管 MCP 或本地 CLI，无遥测。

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

- 一行安装命令由 Agent 自读 INSTALL.md 完成配置
- 托管 MCP 与 Skill+CLI 双通道，适配不支持远程 MCP 的宿主
- 支持多模型一次生成并对比，卡片落位画布（成组、就近）
- 计费与手工制卡一致，花费前报价、超限需确认

## 适用场景

- 让 Claude Code 在对话中直接生成海报图片
- 用 Agent 批量制作配音、音乐和视频片段并整理到画布
- 在 SSH 无图形环境的机器上通过 CLI 持续接入 Flowith

## 场景标签

`图像生成` `视频生成` `语音合成` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L13: Your agent gets Flowith's whole studio: pictures, clips, voice and music from every model Flowith offers, the
> L18: This repository is how every agent gets it: the plugins for Flowith's hosted MCP server, one per host, the
> L66: - **Hosted MCP**, recommended: the plugin points your agent at `https://agent.flowith.io/mcp`, and you sign in with

## 星数曲线

```mermaid
xychart-beta
    title "flowith-ai/canvas-cowork 星数(近 3 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-12-06"]
    y-axis "stars" 38 --> 42
    line [39, 41, 41]
```

2026-11-06 39 → 2026-12-06 41（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `69ebd5912c8c` · [字段定义](../../DATASET.md)*
