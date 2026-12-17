# Valiera00/SPITE

⭐ 40 · TypeScript · AGPL-3.0 · 推送 2026-12-14 · [GitHub](https://github.com/Valiera00/SPITE) · [官网](https://spite.run/) · 个人维护

**面向影视创作者的 AI 前期制作节点画布，自托管接入生图生视频模型**

开源的 AI 影视前期制作工具：以无限节点画布组织提示词、参考图、生图与生视频节点，另有移动端可用的线性 Flow 对话式生成模式。通过 fal.ai 路由多个图像/视频模型，用户自带 API key 直接付费；支持角色一致性 @提及引用、场景/镜头结构、资产库、生成恢复、成本预估与确认阈值、分场景导出分镜 zip。部署到 Vercel 或自托管，需自备 PostgreSQL 与 S3 兼容存储。不做视频剪辑，单用户设计。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 节点画布编排提示词/参考/生图/生视频节点，一键触发生成
- 多模型（Nano Banana Pro、FLUX、Kling、Veo 等）经 fal.ai 路由，按节点切换
- 角色一致性：@FolderName 引用自动接入相关生成
- 生成中断恢复与成本预估、$25 确认阈值

## 适用场景

- 为短片/影片项目搭建分镜与视觉前期规划画布
- 在画布中保持角色/道具/场景的视觉一致性
- 自带 API key 直接对接模型提供商，避开积分制平台
- 导出按场景/镜头命名的分镜包导入剪辑软件

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L5: An open-source studio for AI filmmaking — a node-based visual **Canvas**, plus
> L35: - **Multi-model.** Nano Banana Pro, FLUX, Kling, Seedance, Veo, Wan 3.0,
> L37:  switchable per node, all routed through fal.ai with your own key.

## 星数曲线

```mermaid
xychart-beta
    title "Valiera00/SPITE 星数(近 7 点)"
    x-axis ["2026-11-18", "2026-11-26", "2026-11-27", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-17"]
    y-axis "stars" 34 --> 41
    line [35, 36, 37, 38, 39, 40, 40]
```

2026-11-18 35 → 2026-12-17 40（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `0c33611658d7` · [字段定义](../../DATASET.md)*
