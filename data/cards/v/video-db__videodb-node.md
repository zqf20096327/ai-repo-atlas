# video-db/videodb-node

⭐ 16 · TypeScript · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/video-db/videodb-node) · [官网](https://www.npmjs.com/package/videodb) · 组织维护

**给 AI 应用开发者的视频数据库 Node.js SDK**

VideoDB 的官方 Node.js/TypeScript SDK，提供视频/音频/图像的上传与流式播放、理解与索引、跨索引搜索、向视频提问、时间线编辑剪辑，以及调用 heygen 等模型生成数字人视频。通过远程 MCP 服务器接入 Claude、ChatGPT、Cursor 等 agent 客户端，让 agent 可观看、搜索和剪辑视频。使用需从 VideoDB 控制台获取 API key；npm 安装时会附带下载桌面 Capture 二进制（可用环境变量跳过）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- uploadURL/uploadFile 上传并返回 Video/Audio/Image 对象
- understand 理解通道（语音转录、VLM 画面分析）后建索引再搜索
- video.ask 对单个视频或整个集合提问
- 远程 MCP 服务器 mcp.videodb.io 供 Claude/Cursor 等 agent 客户端接入

## 适用场景

- 为 AI 应用添加视频上传、索引与语义搜索能力
- 让 Claude Code/Cursor 等 agent 通过 MCP 搜索和剪辑视频
- 用时间线编辑器做视频剪辑与后期效果
- 调用外部模型生成说话数字人视频

## 场景标签

`RAG` `语义搜索` `多模态` · 领域:知识与检索

## 证据(README 行号)

> L22: The VideoDB Node.js SDK lets you upload, understand, search, and edit video from Node.js and TypeScript. Full guide
> L26: VideoDB lets an AI agent watch, search and clip video.

## 星数曲线

```mermaid
xychart-beta
    title "video-db/videodb-node 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-12-03 16 → 2027-01-01 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `093c7bd534c8` · [字段定义](../../DATASET.md)*
