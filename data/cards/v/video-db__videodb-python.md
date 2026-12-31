# video-db/videodb-python

⭐ 119 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/video-db/videodb-python) · [官网](https://pypi.org/project/videodb) · 组织维护

**面向 AI 应用的视频数据库 Python SDK**

以编程方式访问 VideoDB 无服务器视频基础设施的客户端 SDK：上传/管理视频、音频、图像，执行语义搜索、场景提取、字幕转写、多轨时间线编辑、实时流处理、屏幕/会议录制、AI 生成媒体、配音翻译与转码等。理解-索引-检索三段式管线，分析器产物可复用并支持自建索引。需从 VideoDB 控制台获取 API key，云端服务计费（提供免费起步额度）。另提供远程 MCP 服务器供 Claude/ChatGPT/Cursor 等 agent 客户端接入。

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

- Understand→Index→Retrieve 三原语检索管线，内置 transcript/vlm/object_detection/ocr 等分析器
- 4 层时间线编辑架构（Assets/Clips/Tracks/Timeline）支持多轨合成、转场、动效、LUT 调色
- 提供远程 MCP 服务器（mcp.videodb.io）供 Claude、ChatGPT、Cursor 等 agent 客户端使用
- 支持实时流处理（RTStream）、屏幕采集、会议录制、WebSocket 事件与沙盒计算

## 适用场景

- 为 AI 应用把视频作为结构化数据进行语义搜索与检索
- 用代码编排多轨视频合成、字幕、配音与转码流程
- 实时处理直播流并提取场景/转写事件
- 让 Claude/ChatGPT/Cursor 等 agent 通过 MCP 直接观看、搜索、剪辑视频

## 场景标签

`RAG` `语义搜索` `多模态` · 领域:知识与检索

## 证据(README 行号)

> L26: VideoDB Python SDK provides programmatic access to VideoDB's serverless video infrastructure. Build AI applications
> L34: - **Claude Code**: `claude mcp add --transport http videodb https://mcp.videodb.io/mcp`

## 星数曲线

```mermaid
xychart-beta
    title "video-db/videodb-python 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-24", "2026-12-31"]
    y-axis "stars" 117 --> 120
    line [118, 119, 119]
```

2026-12-02 118 → 2026-12-31 119（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `4fce67f51b3d` · [字段定义](../../DATASET.md)*
