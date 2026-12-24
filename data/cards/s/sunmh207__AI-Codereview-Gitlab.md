# sunmh207/AI-Codereview-Gitlab

⭐ 1,898 · Python · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/sunmh207/AI-Codereview-Gitlab) · 个人维护 · 中文 README

**基于大模型的 GitLab 自动代码审查工具，带推送与日报**

通过 GitLab webhook 触发，调用大模型对 Merge Request/Push 的代码 diff 进行审查，结果写回 GitLab Note，并可推送钉钉/企业微信/飞书、基于 Commit 记录生成日报。支持 DeepSeek、ZhipuAI、OpenAI、Anthropic、通义千问、Ollama 多后端，提供专业/讽刺/绅士/幽默四种 review 风格。可选 agentic 模式让 LLM 带工具调用（read_file/沙箱 shell）在本地克隆仓库内探索，失败自动降级回 diff_only。提供 Docker 与本地 Python 部署方式及 Streamlit Dashboard。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- webhook 触发的 MR/Push 自动审查，结果写回 GitLab Note
- 兼容 DeepSeek/ZhipuAI/OpenAI/Anthropic/通义千问/Ollama 多模型后端
- agentic 模式：LLM 沙箱内工具调用自主探索代码库，失败自动降级
- 审查结果推送钉钉/企业微信/飞书并自动生成日报

## 适用场景

- 团队接入 GitLab 后在每次 MR 时自动获得 AI 代码审查意见
- 把审查结果推送到钉钉/企业微信/飞书群供成员处理
- 基于 Commit 记录自动整理每日开发进展日报

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L8: 本项目是一个基于大模型的自动化代码审查工具，帮助开发团队在代码合并或提交时，快速进行智能化的审查(Code Review)，提升代码质量和开发效率。
> L44: 当用户在 GitLab 上提交代码（如 Merge Request 或 Push 操作）时，GitLab 将自动触发 webhook
> L45: 事件，调用本系统的接口。系统随后通过第三方大模型对代码进行审查，并将审查结果直接反馈到对应的 Merge Request 或 Commit 的

## 星数曲线

```mermaid
xychart-beta
    title "sunmh207/AI-Codereview-Gitlab 星数(近 19 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 1878 --> 1899
    line [1879, 1880, 1881, 1882, 1883, 1887, 1886, 1889, 1890, 1891, 1892, 1893, 1894, 1893, 1894, 1895, 1897, 1898, 1898]
```

2026-11-25 1,879 → 2026-12-24 1,898（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `25d15c09ee33` · [字段定义](../../DATASET.md)*
