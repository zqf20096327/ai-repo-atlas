# flowith-ai/canvas-cowork

⭐ 48 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/flowith-ai/canvas-cowork) · [官网](https://flowith.io/agent) · 组织维护

**把 Flowith 生成画布接入 AI Agent 的插件、技能与 CLI**

该仓库提供将 Flowith 画布能力接入各类编码 Agent 的载体：按宿主适配的托管 MCP 插件（Claude Code、Codex、Cursor、Antigravity、WorkBuddy、DeepSeek Harness）、一个 SKILL.md 技能，以及一个零依赖 CLI（Node 18+/Bun）。接入后 Agent 可在 Flowith 画布上生成图片、视频、语音、音乐与文本，调用画布编辑工具，并按人工制卡同价计费、消费前报价。接入方式为托管 MCP（OAuth 登录，本机不运行服务）或 Skill+CLI 回退。MIT 许可。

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

- 为 6 个宿主 Agent 提供一行式安装与专属插件
- 托管 MCP（OAuth）与 Skill+CLI 两条接入路径
- Agent 可生成/编辑/组织画布卡片并查看生成结果
- 零依赖 CLI 保留登录态，供无法直连远程 MCP 的宿主使用

## 适用场景

- 在 Claude Code/Codex 等 Agent 会话中直接生成海报、图片、视频
- 让 Agent 在画布上编辑、扩展、重打光已生成的素材
- 远程/无显示环境下通过 CLI 让 Agent 继续使用 Flowith

## 场景标签

`图像生成` `视频生成` `语音合成` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L18: This repository is how every agent gets it: the plugins for Flowith's hosted MCP server, one per host, the
> L53: - **Make** pictures, clips, text, voice-overs and music, on any model Flowith offers, or on several at once to
> L66: - **Hosted MCP**, recommended: the plugin points your agent at `https://agent.flowith.io/mcp`, and you sign in with

## 星数曲线

```mermaid
xychart-beta
    title "flowith-ai/canvas-cowork 星数(近 9 点)"
    x-axis ["2026-12-03", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-25", "2027-01-01", "2027-01-02"]
    y-axis "stars" 40 --> 49
    line [41, 42, 43, 44, 45, 46, 47, 48, 48]
```

2026-12-03 41 → 2027-01-02 48（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `d8a4a61f7a71` · [字段定义](../../DATASET.md)*
