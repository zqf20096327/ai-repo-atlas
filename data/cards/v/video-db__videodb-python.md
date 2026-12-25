# video-db/videodb-python

⭐ 119 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/video-db/videodb-python) · [官网](https://pypi.org/project/videodb) · 组织维护

**给 AI 应用开发者用的视频数据库 Python SDK**

VideoDB 云服务的官方 Python 客户端，提供对无服务器视频基础设施的编程访问：上传/管理视频、音频与图像，通过 Understand→Index→Retrieve 流程生成转录、场景检测、对象检测等分析产物并建立索引，支持语义检索、自然语言搜索与多视频集合查询。另含实时流处理、多轨视频编辑、桌面采集、会议录制、AI 生成图像音频、配音翻译、转码与沙箱计算。需从 VideoDB Console 获取 API key，服务免费起步。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Understand→Index→Retrieve 三原语检索管线，分析产物可复用
- 内置分析器：转录、VLM、对象检测、OCR、品牌/活动/位置识别
- 多轨时间线编辑器（Assets/Clips/Tracks/Timeline）
- 实时流、WebSocket 事件、配音、生成式媒体等扩展能力

## 适用场景

- 为 RAG 应用把视频转为可语义检索的结构化数据
- 构建能观看、搜索并剪辑视频的 AI agent
- 程序化生成多轨视频混剪、字幕与缩略图
- 录制会议/桌面并进行实时转录与索引

## 场景标签

`RAG` `语义搜索` `多模态` · 领域:知识与检索

## 证据(README 行号)

> L26: VideoDB Python SDK provides programmatic access to VideoDB's serverless video infrastructure. Build AI applications
> L99: VideoDB 0.5 separates the retrieval pipeline into three primitives: **Understand → Index → Retrieve**. Understandin

## 星数曲线

```mermaid
xychart-beta
    title "video-db/videodb-python 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-24", "2026-12-25"]
    y-axis "stars" 117 --> 120
    line [118, 119, 119]
```

2026-11-26 118 → 2026-12-25 119（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `a4670dba257d` · [字段定义](../../DATASET.md)*
