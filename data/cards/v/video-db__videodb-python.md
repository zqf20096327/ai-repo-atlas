# video-db/videodb-python

⭐ 118 · Python · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/video-db/videodb-python) · [官网](https://pypi.org/project/videodb) · 组织维护

**面向 AI 应用开发者的视频数据库 Python SDK**

该 SDK 提供对 VideoDB 无服务器视频基础设施的编程访问，将视频作为结构化数据处理：支持上传/管理视频、音频、图像，理解（转写、VLM、目标检测、OCR 等分析器）、建立索引、语义检索与查询聚合，另提供多轨视频编辑、实时流处理、桌面录屏、会议录制、沙箱计算、生成式媒体、配音翻译与转码等能力。面向在自有代码中接入这些 API 的开发者；使用需从 VideoDB Console 获取 API key，新用户有 $10 免费额度，部分能力依赖服务端计费。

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

- Understand → Index → Retrieve 三段式检索管线，分析器工件可复用
- 内置 spoken_words/vlm/object_detection/ocr 等分析器类型
- 四层架构（Assets/Clips/Tracks/Timeline）的程序化视频编辑器
- 远程 MCP 服务器可供 Claude/ChatGPT/Cursor 等 agent 客户端接入

## 适用场景

- 为视频构建语义搜索与问答应用
- 程序化生成多轨视频合成与自动字幕
- 实时处理直播流的场景提取与索引
- 让 AI agent 搜索、理解并剪辑视频

## 场景标签

`RAG` `语义搜索` `多模态` · 领域:知识与检索

## 证据(README 行号)

> L26: VideoDB Python SDK provides programmatic access to VideoDB's serverless video infrastructure. Build AI applications
> L39: The Python SDK below is for writing code against VideoDB yourself.

## 星数曲线

```mermaid
xychart-beta
    title "video-db/videodb-python 星数(近 5 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-12-05"]
    y-axis "stars" 114 --> 119
    line [116, 115, 117, 118, 118]
```

2026-11-02 116 → 2026-12-05 118（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `0754427c9183` · [字段定义](../../DATASET.md)*
