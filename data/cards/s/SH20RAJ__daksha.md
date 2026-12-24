# SH20RAJ/daksha

⭐ 24 · NOASSERTION · 推送 2026-12-15 · [GitHub](https://github.com/SH20RAJ/daksha) · [官网](https://debo.life) · 个人维护

**个人 AI 伴侣与日志应用：把生活记录变成可检索记忆**

原名 Debo.life 的个人智能系统，覆盖日志记录、多模态记忆、语音伴侣与受控代理工作流四大支柱：通过文本、音频、图像、视频与对话采集经历，转为带来源链接的可搜索私人记忆，并提供可执行显式授权任务的上下文 AI 伴侣。架构上由核心 API 管辖身份与授权，Mastra 负责推理与代理，OpenBot 执行计算机任务，LiveKit 传输实时语音，pgvector 支撑记忆检索。当前为文档优先的重启状态，默认分支仅含规格说明，无应用代码。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 多模态日志采集：文本、语音、照片、视频与实时对话
- 带来源链接的记忆系统，基于 PostgreSQL + pgvector
- Mastra 代理与 OpenBot 受权限约束的计算机执行
- 用户数据归属原则：记忆可检查、可编辑、可删除，生物识别默认关闭

## 适用场景

- 记录并检索带出处的个人生活记忆
- 与 AI 伴侣进行实时语音对话与定时通话
- 让代理在授权范围内执行计划性任务

## 场景标签

`AI 助手` `语音 Agent` `多模态` · 领域:对话与助手

## 证据(README 行号)

> L3: **Daksha (formerly Debo.life)** is a personal intelligence system for journaling, multimodal memory, voice companion
> L5: Capture experiences through text, audio, images, video, and conversations. Turn them into private, searchable, sourc
> L73: This is a documentation-first restart. The previous implementation is preserved on **old/2**; that branch must rema

## 星数曲线

```mermaid
xychart-beta
    title "SH20RAJ/daksha 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-24"]
    y-axis "stars" 23 --> 25
    line [24, 24]
```

2026-12-16 24 → 2026-12-24 24（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `d5e835563289` · [字段定义](../../DATASET.md)*
