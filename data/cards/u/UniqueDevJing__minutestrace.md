# UniqueDevJing/minutestrace

⭐ 4 · Python · 推送 2026-12-18 · [GitHub](https://github.com/UniqueDevJing/minutestrace) · [官网](http://182.92.240.104/minutestrace/) · 个人维护 · 中文 README

**给团队用的循证 AI 会议纪要与行动项协作工作台**

MinutesTrace 是一套多租户（workspace_id）会议协作工作台，串联资料上传、音视频/文本转写、纪要生成、跨会议决策谱系与行动项跟踪。纪要按原子事实组装并强制绑定转写片段与时间戳，未经人工批准的版本不能正式导出；跨会议问答为抽取式回答，无证据时拒答。后端 FastAPI + LangGraph + 独立 Worker，前端 Vue 3，检索采用 BM25 + 向量 + RRF + 重排，并提供官方 mcp==2.3.0 服务（8 个工具）供外部智能体接入。生产环境强制 HTTPS、独立管理员口令并拒绝 SQLite。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纪要每条结论可回溯到转写片段与时间戳，无证据拒答
- Agent 仅生成草稿与修订建议，正式纪要须人工批准
- MCP 服务（stdio + Streamable HTTP，8 工具）供 Claude Desktop/Cursor 接入
- ASR 可配置 dashscope/bot/funasr/whisperx 多种提供者

## 适用场景

- 团队会议纪要的生成、审校与版本管理
- 跨会议检索已批准结论并追踪决策时效
- 行动项跨会议跟踪与导出到飞书/钉钉/邮件派单

## 场景标签

`RAG` `语音识别` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L10: MinutesTrace 是一套面向团队会议的**多租户（`workspace_id`）资料、转写、纪要、决策谱系与行动项协作工作台**。它把“原始资料—转写片段—纪要结论—跨会议决策时效—行动项—人工确认”串成一条可审计、可回溯
> L67: |Agent & MCP|LangGraph、阿里云百炼兼容接口、官方 `mcp==2.3.0`（stdio + `/mcp/` Streamable HTTP，8 工具）|
> L176: - **FRAME 事实层**：纪要由原子事实（`facts`，每条强制绑定 `segment_ids`）组装，不直接由原始转写生成；长会议按 `MINUTESTRACE_MINUTES_CHUNK_CHARS` 分块抽取（带重

## 星数曲线

```mermaid
xychart-beta
    title "UniqueDevJing/minutestrace 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-19"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-18 4 → 2026-12-19 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `f79dce4d9c7c` · [字段定义](../../DATASET.md)*
