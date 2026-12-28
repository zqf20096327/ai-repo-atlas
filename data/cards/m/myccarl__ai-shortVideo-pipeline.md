# myccarl/ai-shortVideo-pipeline

⭐ 853 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/myccarl/ai-shortVideo-pipeline) · [官网](https://myccarl.github.io/ai-shortVideo-pipeline/) · 个人维护 · 中文 README

**自托管 AI 短视频工厂：一个想法进，成片出**

自托管的全流程 AI 短视频生成系统：从主题出发经脚本、分镜、逐镜生成、配音字幕到成片，共七层流水线架构（主题/创意/视觉/音频/后期/分发/优化）。画布上将主角、场景、道具关联到每个镜头，支持局部重拍与 480p 草稿→1080p 成片。通过配置接入 Kling、Seedance、Atlas Cloud 等图像/视频后端，Java 网关聚合 DeepSeek/Qwen/GLM 并带故障转移与熔断；按条目计费、预算与月度限额，支持多客户工作区隔离。依赖 Docker 部署。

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

- 24 种效果模板（运镜、转场、产品镜头），单图或双图输入
- 画布资产管理：主角/场景/道具跨镜头复用，变更只标记受影响镜头
- 多模型故障转移与熔断：Resilience4j 保护，失败后端自动轮换
- CLIP 文图一致性门控与音画同步四级自动修复

## 适用场景

- 把商品照片和卖点做成 9:16 带货视频
- 保持同一角色形象拍摄系列短视频
- 按客户隔离工作区并设置月度生成预算
- 本地零成本体验完整流程（WEB_FAKE_PIPELINE=1）

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L3:  Animate a photo or turn a single idea into a finished film.
> L163: - **Seven-layer pipeline architecture**: Topic (L1) → Creative (L2) → Visual (L3) → Audio (L4) → Post-production (
> L69: |🏢 **Multi-customer** Username/password sign-in, one workspace per customer, isolated data and separate limits.|🔌 *

## 星数曲线

```mermaid
xychart-beta
    title "myccarl/ai-shortVideo-pipeline 星数(近 23 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 840 --> 919
    line [871, 873, 879, 885, 889, 894, 899, 902, 907, 911, 912, 913, 867, 868, 871, 846, 847, 848, 849, 848, 849, 852, 853]
```

2026-11-29 871 → 2026-12-28 853（-18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `93dd5e07b792` · [字段定义](../../DATASET.md)*
