# myccarl/ai-shortVideo-pipeline

⭐ 873 · Python · MIT · 推送 2026-11-28 · [GitHub](https://github.com/myccarl/ai-shortVideo-pipeline) · 个人维护 · 中文 README

**中文短视频自动化生产管线：选题到发布一键生成**

面向中文短视频自动化生产的开源工程项目，覆盖选题发现→创意→视觉→音频→后期→分发全流程，采用 FastAPI 编排核心加 Java 网关治理层（鉴权/路由/熔断/计量/可观测）。通过七层解耦架构组织，各层可独立替换；内置多模型故障转移与 Resilience4j 熔断、提示词锚定维持主体一致性、CLIP 图文一致性门控和四级音画同步自动补救。依赖多个商业模型 API key 配置，Docker Compose 一键启动。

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

- 七层管线架构（选题/创意/视觉/音频/后期/分发/优化），层间解耦可独立替换
- Java 网关多模型故障转移与 Resilience4j 熔断，失败供应商自动轮换
- CLIP 图文一致性门控与四级音画同步自动补救策略
- trace_id 跨 Java/Python 传播，Langfuse 调用树与 AOP 无侵入计量

## 适用场景

- 批量生产热点评论、知识科普类中文短视频
- 从选题到成片发布的一键自动化流水线
- 多模型接入下的内容生产成本与稳定性治理

## 场景标签

`视频生成` `提示工程` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L15: `myAiVideos` is an open-source engineering project for automated Chinese-language short-video production, covering 
> L27: - **Seven-layer pipeline architecture**: Topic (L1) → Creative (L2) → Visual (L3) → Audio (L4) → Post-production (L
> L46: |AI Models|DeepSeek · Zhipu GLM-4V · Kling v2.5 · Volcengine / MiniMax TTS · faster-whisper|

## 星数曲线

```mermaid
xychart-beta
    title "myccarl/ai-shortVideo-pipeline 星数(近 25 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 735 --> 885
    line [756, 761, 767, 769, 772, 777, 747, 802, 813, 815, 821, 825, 827, 830, 834, 836, 846, 848, 851, 855, 862, 865, 869, 871, 873]
```

2026-10-28 756 → 2026-11-30 873（+117）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `b34c73d855c8` · [字段定义](../../DATASET.md)*
