# G0d2i11a/demosmith-mcp

⭐ 10 · TypeScript · 推送 2026-11-21 · [GitHub](https://github.com/G0d2i11a/demosmith-mcp) · 个人维护

**MCP server：让 AI agent 录制带动画光标的浏览器演示并生成文档**

基于 Playwright 的 MCP server 与 CLI，供 AI agent 按步骤操作浏览器并录制演示：每步自动截图、屏幕录制（WebM/MP4）、带点击音效的动画光标，结束时生成 Markdown 指南、JSON 步骤、字幕、交互式 HTML 教程与 GIF。TTS 旁白支持 openai/elevenlabs/azure/edge 四种 provider，生成内容支持中英文，输出可用 Mustache 类自定义模板，支持通过 storageState 复用登录态。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 MCP 工具（start/navigate/click/fill/assert 等）驱动浏览器并逐步录制
- 自动产出视频、截图、Playwright trace、Markdown/JSON 步骤、SRT/VTT 字幕、HTML 教程与 GIF
- TTS 旁白支持 OpenAI/ElevenLabs/Azure/Edge 四种 provider，edge 无需 API key
- 生成内容支持中文与英文，支持自定义输出模板

## 适用场景

- 让 Claude Code 等 agent 自动录制产品操作演示
- 批量生成带旁白和字幕的软件教程
- 为功能变更自动产出更新文档与截图

## 场景标签

`浏览器自动化` `语音合成` `教程课程` · 领域:效率与自动化

## 证据(README 行号)

> L3: An MCP (Model Context Protocol) server for automated demo recording with video, documentation, and screenshot genera
> L42: Add to your Claude Code MCP configuration (`~/.claude/mcp.json`):
> L66: |`demosmith_start`|Start a new demo recording session|

## 星数曲线

```mermaid
xychart-beta
    title "G0d2i11a/demosmith-mcp 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-04"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-11-29 10 → 2026-12-04 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `ed81245da283` · [字段定义](../../DATASET.md)*
