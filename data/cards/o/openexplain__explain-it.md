# openexplain/explain-it

⭐ 3 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/openexplain/explain-it) · 组织维护

**自托管工具：把流程图转成交互讲解页与配音 MP4**

Explain It 提供 `.explain` 开放格式与本地应用：从文本、Mermaid 流程图或编码 agent 的代码追踪生成等距风格的讲解内容，经用户确认图与脚本后渲染出带配音、音乐与字幕的 MP4、可离线打开的单文件交互页、SVG/PNG/GIF 等静态产物。通过 npx 或 Docker 自托管运行，内置聊天需自带 LLM key 或本地模型，经 MCP 连接的编码 agent 则无需额外 key。语音模型（Kokoro-82M，约 100 MB）首次使用时下载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 渲染输出 MP4 视频、离线交互页、.srt 字幕与 GitHub 可播放的动画 SVG
- MCP 服务器与本地应用 MIT 开源，可接入 Cursor/VS Code/Claude Code 等编码 agent
- npx 运行自带 ffmpeg，无需另外安装渲染依赖
- 播放器脚本可嵌入任意页面，链接本身携带完整文件、不上传内容

## 适用场景

- 给仓库里的请求链路生成交互式讲解视频供团队阅读
- 在 PR 或文档中嵌入动画图与 TL;DR 卡片说明代码变更
- 用 agent 追踪代码流程并自动产出带配音的讲解页

## 场景标签

`视频生成` `文档解析` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L45: **For voice, video and the visual editor**, start the app. The **local app and MCP server are open source** under t
> L59: The app’s built-in chat needs your own LLM key or a local model.
> L208: Released: v0.13.1. In the web app, a chat with your own LLM key

## 星数曲线

```mermaid
xychart-beta
    title "openexplain/explain-it 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2027-01-01 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `6c7bb9e3b62f` · [字段定义](../../DATASET.md)*
