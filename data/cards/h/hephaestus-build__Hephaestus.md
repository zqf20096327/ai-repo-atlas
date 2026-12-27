# hephaestus-build/Hephaestus

⭐ 24 · Java · MIT · 推送 2026-12-26 · [GitHub](https://github.com/hephaestus-build/Hephaestus) · [官网](https://hephaestus.build) · 组织维护

**面向开发者的自托管 AI 导师，基于工程实践给带证据的反馈**

慕尼黑工业大学开发的开源 AI 导师，围绕团队约定的工程实践（practice）为开发者提供成长辅导。它读取 GitHub/GitLab 的 PR、issue、merge request 与 review，并可用 Slack 消息和 Outline 文档，对照实践目录给出建议与下一步行动，反馈附带引用的证据行。用户可设定私人目标、进行模拟对话，实践档案记录反复出现的反馈。每位成员可选择 In-house、Cloud 或 No AI 模型来源。通过 k3s 单主机或 Kubernetes 上的 Helm chart 自托管部署，当前处于 1.0 release candidate 阶段，仅最新版本有支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 读取 PR/issue/review 并按团队实践目录给出带引用证据的反馈
- 每位成员可选择 In-house/Cloud/No AI 的模型来源策略
- 支持团队自定义实践（practices），含里程碑式 Mentoring Plan
- Helm chart 部署到 k3s 单主机或 Kubernetes 集群

## 适用场景

- 团队或课程为开发者搭建按工程实践反馈的导师系统
- 在提交 PR 前请 AI 检查是否符合团队约定的实践
- 通过模拟对话练习估算工期等困难沟通

## 场景标签

`代码审查` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L4:  Your personal AI mentor.
> L53:  It reads pull requests, merge requests, issues and reviews from connected repositories.
> L66: Each member chooses which AI may answer their questions to Hephaestus: **In-house**, **Cloud**, or **No AI**.
> L81: - **Admins and self-hosters:** you need one Linux host or a Kubernetes cluster, and an AI provider.

## 星数曲线

```mermaid
xychart-beta
    title "hephaestus-build/Hephaestus 星数(近 3 点)"
    x-axis ["2026-11-19", "2026-12-04", "2026-12-27"]
    y-axis "stars" 22 --> 25
    line [23, 24, 24]
```

2026-11-19 23 → 2026-12-27 24（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `f019cb485089` · [字段定义](../../DATASET.md)*
