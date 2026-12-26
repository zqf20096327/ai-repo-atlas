# flowith-ai/canvas-cowork

⭐ 47 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/flowith-ai/canvas-cowork) · [官网](https://flowith.io/agent) · 组织维护

**把 Flowith 画布接入 agent 的插件/技能/CLI 集合**

面向 Claude Code、Codex、Cursor 等编码 agent 的 Flowith 接入工具集：每个宿主一份 hosted MCP 插件、一个 canvas-cowork 技能，以及零依赖 CLI（Node 18+ 或 Bun）。接入后 agent 可在 Flowith 画布上生成图片、视频、文本、配音与音乐，使用画布编辑工具组织卡片，生成按手工卡片同价计费并在花费前报价。登录走 OAuth 或 CLI 会话文件，仅连接 Flowith 自有服务，无遥测，MIT 许可。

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

- 为 6 种 agent 宿主提供 hosted MCP 插件（`https://agent.flowith.io/mcp`，OAuth 登录）
- skill + 零依赖 CLI 双路径，CLI 兜底不能连远程 MCP 的宿主
- agent 可生成/编辑图片、视频、语音、音乐，含 3D Director Stage 与镜头分解
- 计费与手工卡片一致，agent 花费前报价、超限额先询问

## 适用场景

- 让编码 agent 在对话中直接生成图片、视频或配音并放到画布上
- 多个模型同时生成结果供比较挑选
- 在远程/SSH 无显示环境下通过 CLI 保持 agent 与画布连接

## 场景标签

`编码 Agent` `图像生成` `视频生成` `语音合成` · 领域:编码与开发

## 证据(README 行号)

> L13: Your agent gets Flowith's whole studio: pictures, clips, voice and music from every model Flowith offers, the
> L18: This repository is how every agent gets it: the plugins for Flowith's hosted MCP server, one per host, the
> L66: - **Hosted MCP**, recommended: the plugin points your agent at `https://agent.flowith.io/mcp`, and you sign in with

## 星数曲线

```mermaid
xychart-beta
    title "flowith-ai/canvas-cowork 星数(近 8 点)"
    x-axis ["2026-11-27", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-25", "2026-12-26"]
    y-axis "stars" 40 --> 48
    line [41, 42, 43, 44, 45, 46, 47, 47]
```

2026-11-27 41 → 2026-12-26 47（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `b6f7d099d857` · [字段定义](../../DATASET.md)*
