# myccarl/ai-shortVideo-pipeline

⭐ 871 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/myccarl/ai-shortVideo-pipeline) · 个人维护 · 中文 README

**面向内容创作者的中文短视频全自动生产流水线**

开源的中文短视频自动化生产工程，覆盖选题→创意→视觉→音频→后期→分发→优化七层流水线，以 FastAPI 为编排核心、Spring Boot 网关为治理层（鉴权/路由/熔断/计量/可观测）。关键机制包括多模型故障切换与 Resilience4j 熔断、提示词锚定维持人物视觉一致性、CLIP 文图一致性门控、四级音画同步自愈策略；支持 Docker Compose 一键启动，另提供带货视频生成与发布后数据回流（飞书机器人导入抖音/视频号数据）。多数视觉/语音模型依赖第三方付费 API，存在真实调用成本。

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

- 七层解耦流水线架构，各层可独立替换
- Java 网关聚合 DeepSeek/Qwen/GLM，带故障切换与熔断
- CLIP 文图一致性门控与音画同步四级自愈
- trace_id 跨语言传递，Langfuse 调用树可观测

## 适用场景

- 批量生产热点评论、知识科普类中文短视频
- 从商品照片生成带口播与字幕的 9:16 带货视频
- 用假流水线模式零成本本地预览完整创作流程
- 导入发布后数据自动标记爆款并回流选题排序

## 场景标签

`视频生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L15: `myAiVideos` is an open-source engineering project for automated Chinese-language short-video production, covering 
> L27: - **Seven-layer pipeline architecture**: Topic (L1) → Creative (L2) → Visual (L3) → Audio (L4) → Post-production (L

## 星数曲线

```mermaid
xychart-beta
    title "myccarl/ai-shortVideo-pipeline 星数(近 22 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 829 --> 920
    line [836, 846, 848, 851, 855, 862, 865, 869, 871, 873, 879, 885, 889, 894, 899, 902, 907, 911, 912, 913, 867, 868]
```

2026-11-18 836 → 2026-12-17 868（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `691a1cdee72f` · [字段定义](../../DATASET.md)*
