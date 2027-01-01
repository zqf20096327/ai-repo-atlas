# moveroot7-code/ai-video-editor-api

⭐ 121 · HTML · MIT · 推送 2026-12-31 · [GitHub](https://github.com/moveroot7-code/ai-video-editor-api) · 组织维护

**面向开发者的云端视频剪辑 API：自动裁剪、字幕生成与批处理**

提供代码优先的云端视频编辑服务：通过 REST API 与 Python/JavaScript SDK 提交 JSON 作业描述，服务端执行基于场景切换与语音分析的自动裁剪、语音转文字字幕生成（SRT/VTT/JSON，词级时间戳）及渲染导出。作业异步执行，支持批量提交、幂等重试、webhook 回调、分块续传上传与流式输出预览。按 API key 速率限制与套餐并发上限计费，需联网访问托管端点，README 未提供本地部署方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- JSON 声明式作业描述，trim/subtitle/export 可在单请求中组合
- 语音转文字字幕生成，支持 SRT/VTT/JSON 与词级时间戳、置信度分数
- 异步作业队列：job ID 轮询、webhook（HMAC-SHA256 签名）、批量提交与按项错误报告
- 超过 500 MB 的可恢复分块上传与流式渐进输出

## 适用场景

- 用脚本批量裁剪与转码大量视频素材
- 为视频自动生成带词级时间戳的字幕轨道
- 在 CI 管道中集成可复现的视频处理流水线

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L7: AI Video Editor API exposes a code-first interface for automated video trimming, subtitle generation, and scalable s
> L20: - **Server-side processing at scale** — jobs are queued, parallelized, and resumable. Each request returns a job ID
> L30: Initialize the client with your API key and a target region. All requests are authenticated via the `Authorization:

## 星数曲线

```mermaid
xychart-beta
    title "moveroot7-code/ai-video-editor-api 星数(近 4 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-30", "2027-01-01"]
    y-axis "stars" 33 --> 129
    line [41, 120, 121, 121]
```

2026-12-05 41 → 2027-01-01 121（+80）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `2f10b3691a58` · [字段定义](../../DATASET.md)*
