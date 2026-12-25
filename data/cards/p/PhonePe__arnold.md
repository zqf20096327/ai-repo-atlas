# PhonePe/arnold

⭐ 49 · Java · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/PhonePe/arnold) · [官网](https://phonepe.github.io/arnold/) · 组织维护

**自托管代码评审平台：为 GitLab/GitHub 提供工作区与 AI 评审工作流**

PhonePe 开源的自托管代码评审平台，面向 GitLab 与 GitHub 的 MR/PR。提供评审工作区（diff、讨论、草稿评审）、个人合并队列与评审统计，并运行 AI 评审工作流，将行内发现回帖到 MR/PR，模型为用户自带的任意 OpenAI 兼容 LLM。通过 Docker Compose 快速启动，签名镜像发布于 GitHub Container Registry，登录方式、GitLab/GitHub 接入与评审 runner（LOCAL/GITLAB/GITHUB）均需后端配置；状态存储依赖 Aerospike，分析功能可选 Elasticsearch。采用 Apache 2.0 许可。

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

- 提供含 diff、讨论、草稿评审与个人合并队列的评审工作区
- AI 评审工作流将行内建议回帖到 MR/PR
- 支持任意 OpenAI 兼容 LLM（自带模型）
- 评审 runner 支持 LOCAL、GITLAB、GITHUB 三种模式

## 适用场景

- 自托管平台统一评审团队的 GitLab MR 与 GitHub PR
- 让 AI 评审在 MR diff 上留下行内发现
- 用个人合并队列与评审统计管理评审节奏

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: AI-assisted code review for GitLab and GitHub. Arnold gives reviewers a merge-request workspace (diffs, discussions,
> L4: draft reviews, a personal merge queue, review stats) and runs AI review workflows that post inline suggestions back 
> L39: |Review runners|Backend `runner.mode`: `LOCAL`, `GITLAB` or `GITHUB`|

## 星数曲线

```mermaid
xychart-beta
    title "PhonePe/arnold 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-25"]
    y-axis "stars" 39 --> 50
    line [40, 45, 46, 49, 49]
```

2026-11-26 40 → 2026-12-25 49（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `a9f95cb8c729` · [字段定义](../../DATASET.md)*
