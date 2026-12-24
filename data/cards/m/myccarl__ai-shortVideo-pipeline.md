# myccarl/ai-shortVideo-pipeline

⭐ 848 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/myccarl/ai-shortVideo-pipeline) · 组织维护 · 中文 README

**输入一个选题，端到端生成可发布短视频的自托管流水线**

七层流水线（选题→创意→视觉→音频→后期→分发→优化），用 FastAPI 编排加 Spring Boot 网关实现多模型故障转移、熔断、按租户计量与跨语言 trace 观测。质量侧含 prompt 锚定保持人物一致性、CLIP 图文一致性门控、音画同步四级自动修复；默认走 Kling 4.0 Flash 视频与 Image 4.0 关键帧，图像/视频后端可按配置切换并按序回退。带逐镜头审核重生成、多客户工作区与预算限制，Docker Compose 一键启动。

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

- 七层可独立替换的流水线架构（L1-L7）
- Java 网关多模型故障转移 + Resilience4j 熔断 + AOP 计量
- CLIP 图文一致性门控与音画同步自动修复
- 逐镜头审核重生成、每笔模型费用可追溯

## 适用场景

- 自托管批量生产带货短视频（产品图+卖点→9:16 成片）
- 按客户隔离的多工作区视频代运营
- 固定角色/品牌形象贯穿多个镜头的系列内容
- 接入发布后数据反哺选题与结构库

## 场景标签

`视频生成` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L3:  An open-source AI short-video factory: one topic in, a publish-ready video out
> L119: - **Seven-layer pipeline architecture**: Topic (L1) → Creative (L2) → Visual (L3) → Audio (L4) → Post-production (
> L127: - **Pluggable visual backends**: choose the image and video model by config (`VISUAL_IMAGE_PROVIDER` / `VISUAL_VID

## 星数曲线

```mermaid
xychart-beta
    title "myccarl/ai-shortVideo-pipeline 星数(近 23 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 840 --> 919
    line [855, 862, 865, 869, 871, 873, 879, 885, 889, 894, 899, 902, 907, 911, 912, 913, 867, 868, 871, 846, 847, 848, 849]
```

2026-11-25 855 → 2026-12-24 849（-6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `02834901b69f` · [字段定义](../../DATASET.md)*
