# EndemicMedia/claudecoder

⭐ 24 · JavaScript · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/EndemicMedia/claudecoder) · [官网](https://endemicmedia.github.io/claudecoder/) · 组织维护

**用 Claude/OpenRouter 模型自动处理 GitHub PR 并生成代码修改**

ClaudeCoder 是一个 GitHub Action：当 PR 带有 claudecoder 标签时自动触发，读取仓库内容与 PR 描述，通过 AWS Bedrock 或 OpenRouter 调用 Claude 3.7 Sonnet 等模型生成代码修改建议，将变更应用到 PR 分支并在 PR 上留言总结。支持按优先级排列的多模型回退、OpenRouter 免费模型、扩展思考与 128K 输出配置。限制包括建议需人工审查、受模型能力与 API 上下文约束。面向使用 GitHub Actions 的开发团队。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 标签触发的 PR 自动处理流程：分析→生成建议→应用变更→评论总结
- AWS Bedrock 与 OpenRouter 双通道，按模型自动检测 provider
- 优先级模型回退列表，支持 OpenRouter 免费模型
- 可配置 max-tokens（至 128K）、extended thinking 与 thinking budget

## 适用场景

- 给 PR 打标签后让 AI 自动把评审意见转成代码修改
- 用 OpenRouter 免费模型在 CI 中低成本处理例行改动
- 让 AI 修改与现有代码库上下文保持一致

## 场景标签

`编码 Agent` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L19: ClaudeCoder is a GitHub Action that automatically processes pull requests using **multiple AI providers** (AWS Bedr
> L102: 3. Generate code suggestions using Claude 3.7 Sonnet
> L103: 4. Apply the suggested changes to the pull request branch

## 星数曲线

```mermaid
xychart-beta
    title "EndemicMedia/claudecoder 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 23 --> 25
    line [24, 24]
```

2027-01-01 24 → 2027-01-02 24（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `44a190b3a7bd` · [字段定义](../../DATASET.md)*
