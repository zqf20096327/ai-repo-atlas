# video-db/StreamRAG

⭐ 507 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/video-db/StreamRAG) · 组织维护

**给开发者的视频库搜索/播放 Agent 接入方案**

面向开发者的视频检索与流式播放方案：将多视频上传为 VideoDB 集合后，可在 ChatGPT、Claude 或任意 MCP 客户端中自然语言搜索视频、获取 RAG 摘要回答并播放片段。仓库提供 Flask 服务端参考实现（含 openapi.yaml 与提示词），用于自建并发布到 ChatGPT Store；现版同时支持一键添加 Claude/MCP 连接器，视频集合存储在用户 VideoDB 账户中，需 VideoDB API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持在 ChatGPT 与 Claude 中搜索视频集合并播放片段
- 提供 Flask 服务端与 openapi.yaml 参考实现，可发布到 ChatGPT Store
- 提供远程 MCP 服务端地址供 Cursor 等 MCP 客户端接入
- 支持上传多视频建立集合并生成 RAG 摘要回答

## 适用场景

- 在 ChatGPT 里直接搜索自己的视频库并播放关键片段
- 构建视频检索 GPT 并发布到 ChatGPT Store
- 在 MCP 客户端中接入远程视频搜索服务

## 场景标签

`RAG` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L24: Now you can search your video collection in ChatGPT and Claude without building a custom GPT. The collection you up
> L45: It enables developers to:
> L57: - **Install dependencies:** Run `pip install -r requirements.txt` in your terminal.

## 星数曲线

```mermaid
xychart-beta
    title "video-db/StreamRAG 星数(近 4 点)"
    x-axis ["2026-11-18", "2026-11-22", "2026-12-09", "2026-12-11"]
    y-axis "stars" 503 --> 508
    line [504, 506, 507, 507]
```

2026-11-18 504 → 2026-12-11 507（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `35c699e11d63` · [字段定义](../../DATASET.md)*
