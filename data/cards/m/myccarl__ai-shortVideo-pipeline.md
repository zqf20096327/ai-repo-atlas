# myccarl/ai-shortVideo-pipeline

⭐ 849 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/myccarl/ai-shortVideo-pipeline) · [官网](https://myccarl.github.io/ai-shortVideo-pipeline/) · 个人维护 · 中文 README

**从主题到成片的开源 AI 短视频自动化生产流水线**

以 FastAPI 编排、Spring Boot 网关构成的端到端短视频生产系统：输入一个主题，经创意、视觉、音频、后期、分发、优化七层流水线生成可发布视频，支持角色一致性、逐镜头审阅与重生成、电商带货视频与多租户工作区。机制上提供多模型故障转移与熔断（Resilience4j）、CLIP 图文一致性门控、音画同步自动修复、按租户计量计费与全链路追踪（Langfuse）。默认调用 Kling 等商业 API，产生真实 API 费用；可配置本地假流水线零成本运行。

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

- 七层解耦流水线：主题→创意→视觉→音频→后期→分发→优化
- 多模型 failover + 熔断，视觉后端按配置切换并按序回退
- CLIP 图文一致性门控与音画同步四级自动修复
- 逐镜头审阅/单段重生成，每条模型调用费用可计量

## 适用场景

- 批量生成带货短视频并做合规话术检查
- 为自媒体批量产出带配音、字幕、BGM 的解说视频
- 多客户工作室按租户隔离素材与预算额度

## 场景标签

`视频生成` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3:  An open-source AI short-video factory: one topic in, a publish-ready video out
> L119: - **Seven-layer pipeline architecture**: Topic (L1) → Creative (L2) → Visual (L3) → Audio (L4) → Post-production (
> L127: - **Pluggable visual backends**: choose the image and video model by config (`VISUAL_IMAGE_PROVIDER` / `VISUAL_VID

## 星数曲线

```mermaid
xychart-beta
    title "myccarl/ai-shortVideo-pipeline 星数(近 23 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 840 --> 919
    line [865, 869, 871, 873, 879, 885, 889, 894, 899, 902, 907, 911, 912, 913, 867, 868, 871, 846, 847, 848, 849, 848, 849]
```

2026-11-27 865 → 2026-12-26 849（-16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `4282d4fbd949` · [字段定义](../../DATASET.md)*
