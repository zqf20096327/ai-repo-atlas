# myccarl/ai-shortVideo-pipeline

⭐ 867 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/myccarl/ai-shortVideo-pipeline) · 个人维护 · 中文 README

**中文短视频自动化生产流水线：一条命令产出可发布视频**

以 FastAPI 为编排核心、Spring Boot 网关为治理层的端到端中文短视频生产工程，覆盖选题→创意→画面→音频→后期→分发七层流程，各层解耦可独立替换。网关聚合 DeepSeek/Qwen/GLM，带 Resilience4j 熔断与多模型自动切换；质量环节含 prompt 锚定、CLIP 图文一致性拦截、音画同步四级修复；跨语言 trace_id 与 Langfuse 提供调用链观测，AOP 按租户计量 token 与成本。Docker Compose 一键启动，真实 API 冒烟测试需设置费用上限。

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

- 七层解耦流水线：选题→创意→画面→音频→后期→分发→优化
- Java 网关多模型 failover + Resilience4j 熔断，按租户计量 token/成本
- CLIP 图文一致性门控与音画同步四级自动修复
- SSE 进度流、单段重生成，支持 --fake 零成本假流水线

## 适用场景

- 批量自动生产热点评论、知识讲解类中文短视频
- 为自媒体团队提供从选题到成片的无人化流水线
- 在同一分镜下对比多个视频生成模型的效果
- 搭建带计费与观测的多模型内容生成平台

## 场景标签

`LLM 可观测性` `视频生成` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L15: `myAiVideos` is an open-source engineering project for automated Chinese-language short-video production, covering 
> L46: |AI Models|DeepSeek · Zhipu GLM-4V · Kling v2.5 · Volcengine / MiniMax TTS · faster-whisper|

## 星数曲线

```mermaid
xychart-beta
    title "myccarl/ai-shortVideo-pipeline 星数(近 22 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 827 --> 920
    line [834, 836, 846, 848, 851, 855, 862, 865, 869, 871, 873, 879, 885, 889, 894, 899, 902, 907, 911, 912, 913, 867]
```

2026-11-17 834 → 2026-12-16 867（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `e42cc5a04d13` · [字段定义](../../DATASET.md)*
