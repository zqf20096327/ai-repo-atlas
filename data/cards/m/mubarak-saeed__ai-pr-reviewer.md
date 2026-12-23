# mubarak-saeed/ai-pr-reviewer

⭐ 4 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/mubarak-saeed/ai-pr-reviewer) · [官网](https://github.com/mubarak-saeed/ai-pr-reviewer#readme) · 个人维护

**给开发者提供零服务器 AI 代码评审的 GitHub Action**

以 GitHub Action 形式运行的零服务器 PR 评审工具，采用 BYOK 模式：用户自带 Gemini/OpenAI/Anthropic API key，代码 diff 仅发送到所选 provider。提供可更新的总结评论与行内评论，重跑不重复，支持 suggestion 格式的修改建议、密钥脱敏、prompt 注入防护、大 PR 分块并行评审、monorepo 路径过滤与 JSON 质量报告。无服务器无数据库，diff 不被本项目保留。限制：仅作首轮评审，不支持 fork PR 使用仓库 secrets，评审结果可能出错需人工确认。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零服务器、BYOK：使用自己的 API key，无服务器与数据库
- 总结评论可更新且行内评论带指纹去重，支持 /ai-ignore 永久屏蔽
- 密钥脱敏与 prompt 注入防护：diff 作为不可信数据处理，输出经 schema 校验
- 大 PR 分块并行评审、monorepo 范围控制与路径评审策略

## 适用场景

- 在 GitHub CI 中对每个 PR 自动生成首轮代码评审
- monorepo 中按路径配置不同评审策略
- 以 JSON 报告输出评审指标供仪表盘使用

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L8: An open-source, **zero-server** GitHub Action that reviews Pull Requests with AI.
> L22: - 🔌 Providers: Google Gemini (default), OpenAI, Anthropic — behind one interface

## 星数曲线

```mermaid
xychart-beta
    title "mubarak-saeed/ai-pr-reviewer 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-21 3 → 2026-12-23 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `7e53825db2f5` · [字段定义](../../DATASET.md)*
