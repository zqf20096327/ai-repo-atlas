# octopusreview/octopus

⭐ 119 · TypeScript · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/octopusreview/octopus) · [官网](https://mergwell.ai) · 组织维护

**面向 PR 的 AI 代码审查工具，支持四大代码托管平台**

Mergwell 为 GitHub、GitLab、Bitbucket、Forgejo 的拉取请求提供 AI 审查：生成审查摘要、按严重度排序的发现项与建议修复，可在 PR 内联展示或通过 CLI 在终端执行。索引仓库上下文并读取 `.octopus.md`、`AGENTS.md`、`CLAUDE.md` 规则文件作为团队约定。提供云托管与自托管（Docker Compose 部署）两种形态，支持组织级模型配置与自带 API key。许可为 Modified MIT（含商业署名条件），Cloud 版按用量计费。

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

- 支持 GitHub/GitLab/Bitbucket/Forgejo 四平台的内联审查与 CLI 审查
- 索引仓库上下文与知识文档，读取 .octopus.md/AGENTS.md/CLAUDE.md 规则
- 云托管与自托管（Docker Compose）两种部署方式
- 输出严重度分级、类别评分与明确的审查覆盖说明

## 适用场景

- 团队 PR 合并前自动获得严重度分级的审查意见
- 自托管部署以掌控代码与模型配置
- 在终端工作流中用 CLI 对代码变更做审查

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: AI code review for your pull requests. Get a review summary, severity-ranked findings and suggested fixes in GitHub,
> L58: - **Choose your AI provider:** organization-level model settings and support for your own API keys. See model disco

## 星数曲线

```mermaid
xychart-beta
    title "octopusreview/octopus 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-09", "2026-12-17", "2026-12-19", "2027-01-01"]
    y-axis "stars" 114 --> 120
    line [115, 116, 117, 118, 119, 119]
```

2026-12-03 115 → 2027-01-01 119（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `a26d620b2255` · [字段定义](../../DATASET.md)*
