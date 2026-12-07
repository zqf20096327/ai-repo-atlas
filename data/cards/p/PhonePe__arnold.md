# PhonePe/arnold

⭐ 49 · Java · Apache-2.0 · 推送 2026-11-26 · [GitHub](https://github.com/PhonePe/arnold) · [官网](https://phonepe.github.io/arnold/) · 组织维护

**自托管代码评审平台：为 GitLab/GitHub MR/PR 提供 AI 评审**

PhonePe 开源的自托管平台，部署在 GitLab 与 GitHub 之上：为评审者提供合并请求工作区（diff、讨论、草稿评审、个人合并队列、评审统计），并运行 AI 评审工作流，将行内建议回帖到 MR/PR。模型由用户自带，使用任意 OpenAI 兼容接口。部署依赖 Docker/Podman 与 Compose，后端使用 Aerospike 存储状态，Elasticsearch 为可选的分析组件，认证需配置 GitLab OAuth 或 GitHub App。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 评审工作区：diff、讨论、草稿评审、个人合并队列与评审统计
- AI 评审工作流将行内发现回帖至 MR/PR
- 支持任意 OpenAI 兼容模型（用户自带）
- 提供 server/ui/runner 三个签名镜像的容器化部署

## 适用场景

- 团队在 GitLab/GitHub 上建立自托管的 AI 辅助代码评审流程
- 用个人合并队列管理待评审的合并请求
- 接入自有 OpenAI 兼容模型生成行内评审建议

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: AI-assisted code review for GitLab and GitHub. Arnold gives reviewers a merge-request workspace (diffs, discussions,
> L4: draft reviews, a personal merge queue, review stats) and runs AI review workflows that post inline suggestions back 

## 星数曲线

```mermaid
xychart-beta
    title "PhonePe/arnold 星数(近 7 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-07"]
    y-axis "stars" 0 --> 53
    line [3, 14, 40, 45, 46, 49, 49]
```

2026-11-22 3 → 2026-12-07 49（+46）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `6c58148a71d1` · [字段定义](../../DATASET.md)*
