# Avyayalaya/agent-council

⭐ 15 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/Avyayalaya/agent-council) · [官网](https://avyayalaya.github.io/agent-council/) · 个人维护

**四评审加仲裁者的文本质量评审委员会工具**

对用户撰写、AI 生成或人机共同创作的文本运行评审流程：四个评审角色分别检查论证、证据、语气与目的，独立仲裁者汇总结果输出可审查的裁决，默认路径可生成修订提案并复审，保留原稿。运行时可选择已配置的 CLI（claude、经 ACP 的 copilot、ollama）、LM Studio HTTP 服务或离线 mock，核心包不要求 provider SDK 或 API key。提供 Python 包、Claude Code 插件与 MCP server 三种安装形态，并支持个人语气档案文件注入评审上下文。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四评审（论证/证据/语气/目的）加独立仲裁者的裁决流程
- 可插拔运行时：claude CLI、Copilot CLI（ACP）、ollama、LM Studio 或离线 mock
- 个人语气档案：写作样本加显式偏好，通过 context_refs 供 Voice 角色读取
- 提供 Claude Code 插件与 MCP server（council_review/council_provenance 工具）

## 适用场景

- 发布前对文章或预算说明做论证与证据核查
- 评审 AI 生成的文本并生成有边界的修订提案
- 通过语气档案让评审保留个人写作风格偏好

## 场景标签

`多智能体` `AI 写作` · 领域:Agent 开发

## 证据(README 行号)

> L7: Review text you write, AI generates, or you create together. Four reviewers examine its argument, evidence, voice an
> L112: The core package has no required provider SDK or API key. Choose a runtime:
> L156: claude plugin marketplace add Avyayalaya/agent-council

## 星数曲线

```mermaid
xychart-beta
    title "Avyayalaya/agent-council 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-14", "2027-01-01"]
    y-axis "stars" 13 --> 16
    line [14, 15, 15]
```

2026-12-03 14 → 2027-01-01 15（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `ba06e3a27258` · [字段定义](../../DATASET.md)*
