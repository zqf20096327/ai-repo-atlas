# sabbirhasan2304-sys/ai-video-editor

⭐ 5 · TypeScript · MIT · 推送 2026-12-08 · [GitHub](https://github.com/sabbirhasan2304-sys/ai-video-editor) · 个人维护

**本地 AI 视频编辑器：Agent 通过 34 个 MCP 工具剪辑、加字幕、调色并导出视频**

由 MCP 服务器与浏览器时间线 UI 组成：AI Agent（Claude Code 或任意 stdio MCP 客户端）调用 34 个工具对真实视频执行剪切去静音、SRT/Whisper 字幕、缩放、调色、图形字幕卡与 MP4 导出，渲染由 ffmpeg 完成，图形由内置渲染器绘制；用户可在同一时间线实时观看并手动修改或撤销。仅支持 macOS (Apple Silicon) 实测，Linux/Windows 代码路径未测试；Whisper 自动字幕在本版本未运行，字幕可经 SRT 导入。Node.js 22.12+ 与 ffmpeg 为必需。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 34 个 MCP 工具：查看/分析（静音、场景、响度）/编辑（35 种操作）/QA/导出
- 浏览器时间线与 Agent 并行编辑，200 步撤销，每个 Agent 有独立光标
- 内置图形渲染器绘制标题、动态文字、19 种字幕样式，支持孟加拉文等复杂文种
- 本地运行，MIT 许可，默认安装无付费依赖

## 适用场景

- 让 Agent 自动剪掉课程录像的静音并导入字幕导出
- 把横屏素材重新取景为竖屏短视频
- 通过自然语言给视频加调色、缩放与图形元素后批量导出

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L3: **Studio is a video editor that an AI agent (Claude, or any client of the Model Context Protocol) edits through 34 M
> L106: The MCP server is `mcp/server.mjs`. It talks to the Studio server over HTTP, so **`npm start` must be running** wh
> L174: Studio runs with Node.js and ffmpeg alone (plus the npm packages `npm install` brings, among them the canvas libra

## 星数曲线

```mermaid
xychart-beta
    title "sabbirhasan2304-sys/ai-video-editor 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-10 5 → 2026-12-12 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `992928e4b617` · [字段定义](../../DATASET.md)*
