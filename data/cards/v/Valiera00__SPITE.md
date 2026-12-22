# Valiera00/SPITE

⭐ 41 · TypeScript · AGPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/Valiera00/SPITE) · [官网](https://spite.run/) · 个人维护

**面向影视创作者的 AI 前期制作节点画布与生成工具**

开源的 AI 影视前期制作工作台，提供节点式无限画布（Canvas）与线性对话式生成模式（Flow，支持手机）。用户接入自己的 fal.ai API key，调用 FLUX、Kling、Veo 等图像/视频模型；支持角色一致性（@文件夹引用）、场景/镜头原语、资产库、成本预估与生成恢复，导出按场景分文件夹的分镜 zip，可放入 Premiere/Resolve。限制：不做视频剪辑、单用户设计、无订阅/积分制。需自备 PostgreSQL 与 S3 兼容存储，通过 Vercel 或 Node 20+ 自托管。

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

- 节点画布上编排多模型图像/视频生成（fal.ai 路由，自有 key）
- @Folder 角色一致性：命名文件夹引用自动接入每次生成
- 生成中断恢复：从 fal.ai 24h 保留窗口拉回已完成任务
- 分镜 zip 导出，按场景分目录、按镜头序命名

## 适用场景

- 为短片或广告搭建角色与场景的前期视觉板
- 在一张画布上管理多模型生成的分镜图与视频
- 团队外部个人创作者绕开积分制直接向模型服务商付费

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L5: An open-source studio for AI filmmaking — a node-based visual **Canvas**, plus
> L24: - **Node canvas.** Drag prompts, references, image generators, and video
> L37:  switchable per node, all routed through fal.ai with your own key.

## 星数曲线

```mermaid
xychart-beta
    title "Valiera00/SPITE 星数(近 8 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-11-27", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-19", "2026-12-22"]
    y-axis "stars" 34 --> 42
    line [35, 36, 37, 38, 39, 40, 41, 41]
```

2026-11-23 35 → 2026-12-22 41（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `068f6deda3ce` · [字段定义](../../DATASET.md)*
