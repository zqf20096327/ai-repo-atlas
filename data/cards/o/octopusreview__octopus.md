# octopusreview/octopus

⭐ 119 · TypeScript · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/octopusreview/octopus) · [官网](https://mergwell.ai) · 组织维护

**给 PR 做 AI 代码审查，支持 GitHub/GitLab/Bitbucket/Forgejo**

Mergwell 提供 AI 代码审查服务：读取拉取请求并生成审查摘要、按严重程度排序的发现与建议修复，通过内联评论发布在 GitHub、GitLab、Bitbucket 和 Forgejo 上。提供 Cloud 托管、自托管（Docker Compose 部署）和原生 CLI 三种使用方式。审查结合仓库上下文索引、知识文档与 .mergwell.md/AGENTS.md/CLAUDE.md 规则文件；支持组织级模型配置与自带 API key。许可证为 Modified MIT，含商业署名条款。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 生成审查摘要、严重级别排序的发现与内联建议修复
- 基于仓库上下文索引与 .mergwell.md/AGENTS.md/CLAUDE.md 规则审查
- Cloud / 自托管 / 原生 CLI 三种部署方式
- 支持配置自有 AI provider 与 API key

## 适用场景

- PR 合并前获得带严重级别的 AI 审查意见
- 自托管在私有基础设施中审查企业代码库
- 通过 CLI 在终端工作流中运行代码审查

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: AI code review for your pull requests. Get a review summary, severity-ranked findings and suggested fixes in GitHub,
> L52: Deploy Mergwell on infrastructure you manage, with control over configuration and model providers. Follow the self-

## 星数曲线

```mermaid
xychart-beta
    title "octopusreview/octopus 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-09", "2026-12-17", "2026-12-19", "2027-01-02"]
    y-axis "stars" 114 --> 120
    line [115, 116, 117, 118, 119, 119]
```

2026-12-04 115 → 2027-01-02 119（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `5f079082efc6` · [字段定义](../../DATASET.md)*
