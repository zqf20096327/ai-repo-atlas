# octopusreview/octopus

⭐ 119 · TypeScript · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/octopusreview/octopus) · [官网](https://octopus-review.ai) · 组织维护

**为团队在代码托管平台自动生成 PR AI 审查的服务**

面向使用 GitHub、GitLab、Bitbucket 或 Forgejo 的开发团队，对 pull request 生成审查摘要、按严重度排序的问题清单与建议修复，并在代码托管界面内联展示。提供两种形态：Mergwell Cloud（托管服务，按用量计费）与 Self-hosted（Docker Compose 部署到自有基础设施）。支持仓库上下文索引、知识文档与规则文件读取，可配置组织级模型与自带 API key；另提供 CLI 用于终端审查工作流。许可证为 Modified MIT，含商业署名条件。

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

- 在 GitHub/GitLab/Bitbucket/Forgejo 内联展示严重度分级的问题与建议修复
- 支持 Docker Compose 自托管，可配置自有模型 provider 与 API key
- 读取仓库索引上下文及 .octopus.md/AGENTS.md/CLAUDE.md 规则文件
- 提供 CLI 供终端工作流审查，输出类别评分与审查覆盖情况

## 适用场景

- 团队 CI 中对每个 PR 自动生成审查意见与修复建议
- 私有网络环境下自托管部署，审查内部 Forgejo 仓库
- 统一配置组织级 AI provider 与模型策略

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: AI code review for your pull requests. Get a review summary, severity-ranked findings and suggested fixes in GitHub,
> L52: Deploy Mergwell on infrastructure you manage, with control over configuration and model providers. Follow the self-

## 星数曲线

```mermaid
xychart-beta
    title "octopusreview/octopus 星数(近 6 点)"
    x-axis ["2026-11-29", "2026-12-05", "2026-12-09", "2026-12-17", "2026-12-19", "2026-12-28"]
    y-axis "stars" 114 --> 120
    line [115, 116, 117, 118, 119, 119]
```

2026-11-29 115 → 2026-12-28 119（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `1e3087fe4f0c` · [字段定义](../../DATASET.md)*
