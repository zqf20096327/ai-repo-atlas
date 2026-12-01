# Harm0ny-AI/Video2Agent

⭐ 9 · Python · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/Harm0ny-AI/Video2Agent) · [官网](https://awesome-dsh-plugin.com/p/Harm0ny-AI/DSH-Video2Agent--packages-dsh-video2agent/) · 组织维护 · 中文 README

**把 YouTube/B 站/抖音/本地视频变成 agent 可检索知识库的 MCP 服务器**

以 MCP 服务器、DSH 插件或 CLI 形式运行的本地视频索引与检索工具：读取字幕或语音识别转录、屏幕文字 OCR、场景切分与关键帧，建立本地可搜索库；提供 11 个 MCP 工具覆盖索引、摘要、检索、读转录区间与取帧证据，答案附时间码；支持 1–10 个视频对比，文本优先按需加载像素以降低 token 用量。本地优先，云 ASR/OCR 与平台登录均为可选。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 11 个专注 MCP 工具（ingest/digest/read/search/evidence/frames 等）
- 本地优先索引，文本优先、按需取帧，宣称约 99% token 减少（Video-MME 87.8%）
- 支持 YouTube、Bilibili、抖音与本地视频文件，跨平台搜索
- 可选本地语音识别与 OCR，云端 ASR/OCR 也可选接入

## 适用场景

- 让 Claude/Cursor 等 MCP 客户端回答视频内容问题并给出时间码证据
- 把收藏的教程/演讲批量索引为可检索知识库
- 对比多个视频教程的共识与分歧

## 场景标签

`语音识别` `OCR` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L14:  Turn YouTube, Bilibili, Douyin, and local videos into a searchable agent knowledge base — run as a standard MCP se
> L112: - **11 focused MCP tools**: `video_ingest`, `video_digest`, `video_read`, `video_search`, `video_evidence`, `video

## 星数曲线

```mermaid
xychart-beta
    title "Harm0ny-AI/Video2Agent 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-01"]
    y-axis "stars" 8 --> 10
    line [9, 9]
```

2026-11-30 9 → 2026-12-01 9（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `a899f64f4766` · [字段定义](../../DATASET.md)*
