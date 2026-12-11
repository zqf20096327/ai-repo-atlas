# myccarl/ai-shortVideo-pipeline

⭐ 911 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/myccarl/ai-shortVideo-pipeline) · 个人维护 · 中文 README

**AI 中文短视频自动生产流水线：一键从选题到成片**

开源的中文短视频自动化工程项目，覆盖选题发现→创意生成→视觉→音频→后期→分发七层流水线，各层解耦可独立替换。以 FastAPI 为编排核心，Java 网关承担鉴权、路由、熔断、计量与可观测性；多模型故障自动切换，配 AI 一致性治理（prompt 锚定、CLIP 图文一致性门控、音画同步四级自动挽救）。依赖 Docker Compose 部署，文本/视频/语音模型需配置相应 API key；提供飞书集成与浏览器本地工作台两种使用路径，并有无外部调用的 fake pipeline 模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 七层流水线架构，各层解耦、可独立替换
- Java 网关聚合 DeepSeek/Qwen/GLM，Resilience4j 熔断与多模型故障切换
- CLIP 图文一致性门控与音画同步四级自动挽救
- trace_id 跨 Java/Python 贯通，Langfuse 调用树可观测

## 适用场景

- 批量自动生成热点评论、知识讲解类短视频
- 搭建带质量门控与成本计量的多模型视频生成服务
- 在浏览器工作台中逐片段审核再合成成片

## 场景标签

`视频生成` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L15: `myAiVideos` is an open-source engineering project for automated Chinese-language short-video production, covering 
> L28: - **Multi-model failover + circuit breaker**: Java gateway aggregates DeepSeek / Qwen / GLM with Resilience4j prote
> L46: |AI Models|DeepSeek · Zhipu GLM-4V · Kling v2.5 · Volcengine / MiniMax TTS · faster-whisper|

## 星数曲线

```mermaid
xychart-beta
    title "myccarl/ai-shortVideo-pipeline 星数(近 24 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 812 --> 920
    line [821, 825, 827, 830, 834, 836, 846, 848, 851, 855, 862, 865, 869, 871, 873, 879, 885, 889, 894, 899, 902, 907, 911, 911]
```

2026-11-12 821 → 2026-12-11 911（+90）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `960229d6a694` · [字段定义](../../DATASET.md)*
