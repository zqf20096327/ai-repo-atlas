# myccarl/ai-shortVideo-pipeline

⭐ 852 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/myccarl/ai-shortVideo-pipeline) · [官网](https://myccarl.github.io/ai-shortVideo-pipeline/) · 个人维护 · 中文 README

**自托管 AI 短视频生成流水线：一个选题产出成片**

自托管的短视频生产系统：输入选题或产品照片，经七层流水线（选题→创意→视觉→音频→后期→分发→优化）生成含旁白、字幕、音乐的成片。画布统一管理主角、场景、道具并与镜头关联，支持逐镜头重拍、480p 草稿转 1080p 成片。生成前给出成本估算，按片段计费，支持每视频预算与月度限额、多客户工作区隔离。技术栈为 FastAPI + Spring Boot 网关 + Vue 3 前端，依赖 Kling、DeepSeek 等外部模型 API，MIT 许可。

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

- 画布式资产管理：主角/场景/道具复用，改一处仅标记相关镜头重拍
- 多模型故障转移与熔断：Java 网关按序回退视频后端
- CLIP 文图一致性门控与音画同步四级自动补救
- 逐片段计费追踪、预算与月度限额

## 适用场景

- 从选题自动产出带旁白字幕的短视频
- 把产品照片做成 9:16 带价格卡的带货视频
- 多客户环境下隔离数据并分别限额地批量生产视频

## 场景标签

`视频生成` `LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3:  An open-source AI short-video factory: one topic in, a publish-ready video out
> L133: - **Seven-layer pipeline architecture**: Topic (L1) → Creative (L2) → Visual (L3) → Audio (L4) → Post-production (
> L20:  Click to play. Made end to end by the pipeline: Kling Image 4.0 keyframes, Kling 4.0 Flash video, AI voiceover, mu

## 星数曲线

```mermaid
xychart-beta
    title "myccarl/ai-shortVideo-pipeline 星数(近 23 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 840 --> 919
    line [869, 871, 873, 879, 885, 889, 894, 899, 902, 907, 911, 912, 913, 867, 868, 871, 846, 847, 848, 849, 848, 849, 852]
```

2026-11-28 869 → 2026-12-27 852（-17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `39fb794d7257` · [字段定义](../../DATASET.md)*
