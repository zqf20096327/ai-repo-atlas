# bybash/explain-it

⭐ 3 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/bybash/explain-it) · 个人维护

**把流程描述生成为等距风格解说视频的自托管工具，自带配音与字幕**

explAIn-it 接受用户以自然语言或 Mermaid 流程图描述的流程（登录、CI 流水线、订单、业务流程等），由 LLM 起草流程图与脚本，经用户批准后渲染为带配音、音乐和字幕的 MP4。输出还包括离线单文件交互页 explainer.html、竖版视频、GIF、SVG/PNG 图和 Markdown 摘要。通过 npx 或 Docker 在本机运行，不托管任何服务；LLM key 自备，支持 OpenRouter、Anthropic API 或任何 OpenAI 兼容端点（含 Ollama、LM Studio）。渲染依赖 Chrome/Chromium 与 ffmpeg；语音默认使用 Kokoro-82M 模型（约 100 MB），其他语言需从 Hugging Face 安装语音模型。从 IDE 中以 MCP 方式接入时，需用户逐步批准图与脚本才会渲染。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 聊天描述流程后由 LLM 起草图与脚本，批准后渲染 MP4（配音/音乐/字幕）
- 生成单文件离线交互页 explainer.html，支持分步演示与演讲者备注
- 通过 MCP 接入 Cursor、VS Code、Claude Code 等 IDE agent
- npx/Docker 本机运行；LLM 端点自选，包括本地模型

## 适用场景

- 把代码库里的登录或 OAuth 流程讲解成一段解说视频
- 为 Pull Request 生成 GIF、TL;DR 卡片和摘要说明代码改动
- 制作可在会议中分步演示、可嵌入网页的交互式流程讲解页
- 生成适配 YouTube Shorts 的竖版流程解说视频

## 场景标签

`视频生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L7: explAIn-it drafts the graph for you to approve, writes a script, lets you pick
> L121: Released: v0.8.0. In the web app, a chat with your own LLM key
> L123: the same over MCP, waiting for your approval at each step, and explain a

## 星数曲线

```mermaid
xychart-beta
    title "bybash/explain-it 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-23"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-19 3 → 2026-12-23 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `07e064b273dd` · [字段定义](../../DATASET.md)*
