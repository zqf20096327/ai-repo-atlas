# flowith-ai/canvas-cowork

⭐ 46 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/flowith-ai/canvas-cowork) · [官网](https://flowith.io/agent) · 组织维护

**让各类 coding agent 接入 Flowith 画布生成图片/音视频/3D 的插件与 CLI**

该仓库提供把 Flowith 创作画布接入 agent 的三种途径：面向各宿主（Claude Code、Codex、Cursor 等）的托管 MCP 插件、canvas-cowork 技能文件、以及零依赖 CLI（Node 18+ 或 Bun，npx 安装）。接入后 agent 可在 Flowith 画布上生成图片、视频、文字、配音与音乐，调用画布编辑工具（变体、放大、补光、口型同步等），结果以卡片形式落在画布上并按手工制作同等计费。托管路径走 OAuth 登录，本地不运行组件；无法添加远程 MCP 的宿主经 CLI 登录使用。MIT 许可。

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

- 为 6 个 agent 宿主提供各自的插件安装方式（托管 MCP）
- 零依赖 CLI 作为无法接入远程 MCP 的宿主的回退路径
- agent 生成结果以卡片写入 Flowith 画布，支持分组与布局
- OAuth 登录、CLI 独立会话存储于 ~/.flowith/，无遥测

## 适用场景

- 让 Claude Code / Codex 等编码 agent 在对话中直接生成海报、视频与配音
- 把多模型生成结果统一沉淀到 Flowith 画布做编辑与组织
- 在 SSH 无显示环境通过链接+验证码完成 agent 接入

## 场景标签

`编码 Agent` `图像生成` `视频生成` `语音合成` · 领域:编码与开发

## 证据(README 行号)

> L18: This repository is how every agent gets it: the plugins for Flowith's hosted MCP server, one per host, the
> L66: - **Hosted MCP**, recommended: the plugin points your agent at `https://agent.flowith.io/mcp`, and you sign in with
> L68: - **Skill + CLI**, for hosts that can't add a remote MCP server: the skill drives a zero-dependency CLI on Node 18+

## 星数曲线

```mermaid
xychart-beta
    title "flowith-ai/canvas-cowork 星数(近 7 点)"
    x-axis ["2026-11-19", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18"]
    y-axis "stars" 40 --> 47
    line [41, 42, 43, 44, 45, 46, 46]
```

2026-11-19 41 → 2026-12-18 46（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `57006206ad3e` · [字段定义](../../DATASET.md)*
