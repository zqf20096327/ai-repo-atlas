# hephaestus-build/Hephaestus

⭐ 24 · Java · MIT · 推送 2026-12-24 · [GitHub](https://github.com/hephaestus-build/Hephaestus) · [官网](https://hephaestus.build) · 组织维护

**面向开发者的 AI 导师：基于 PR/issue 提供工程实践反馈**

Hephaestus 是慕尼黑工业大学开发的开源 AI 导师，读取已连接仓库中的 pull request、merge request、issue、review，以及可选的 Outline 集合与 Slack 频道消息，依据团队约定的实践目录（可自建）给出下一步建议并引用证据；反馈以无评分排名的形式呈现在工作、Practice profile 或对话中。支持 GitHub 与 GitLab，用户可按成员选择 In-house、Cloud 或 No AI 模型策略。自托管需 Linux 主机或 Kubernetes 集群及一个 AI provider，通过 k3s 或 Helm chart 安装，目前处于 1.0 候选版本。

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

- 基于实践目录对 PR/issue/review 生成带证据引用的改进建议
- 成员可选 In-house/Cloud/No AI 三档模型使用策略
- 支持 GitHub、GitLab、Slack、Outline 及 Chrome 扩展集成
- 通过 Helm chart 在 k3s 或 Kubernetes 上自托管

## 适用场景

- 课程或团队为学习者与开发者配置实践反馈平台
- 教学者与团队主管用 workspace 管理课程或项目团队的实践设置
- 管理员在自有 Linux 主机或 K8s 集群上自托管部署
- 研究人员在 TUM 研究平台上研究 AI 反馈对工程实践的影响

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L4:  Your personal AI mentor.
> L5:  Get better at the work you already do. Hephaestus reads your pull requests and issues, and it can tell you what mat
> L50: AI writes it and can make mistakes, so check it against the evidence it cites.

## 星数曲线

```mermaid
xychart-beta
    title "hephaestus-build/Hephaestus 星数(近 3 点)"
    x-axis ["2026-11-19", "2026-12-04", "2026-12-24"]
    y-axis "stars" 22 --> 25
    line [23, 24, 24]
```

2026-11-19 23 → 2026-12-24 24（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `c47eb3a46827` · [字段定义](../../DATASET.md)*
