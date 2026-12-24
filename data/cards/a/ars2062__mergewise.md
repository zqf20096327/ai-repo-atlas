# ars2062/mergewise

⭐ 4 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/ars2062/mergewise) · [官网](https://ars2062.github.io/mergewise/) · 个人维护

**自托管 GitLab MR 的 AI 代码审查机器人**

自托管服务，接入 GitLab 项目后对每个 merge request 生成行内标记评论（bug:/suggested:/question:/nit:），支持草稿笔记、直接发布或人工审批三种投递模式；可回复线程、自动填充 MR 标题与描述，提供 /ai-review 等命令。读取 AGENTS.md 与约定文档做四轮检查，带项目记忆、插件系统（Skill 包与代码插件）、提示词分层覆盖、成本与 agent trace 看板、SSO 与角色权限。单容器部署，需 Postgres；不批准或合并 MR，仅评论。模型可自托管，代码不离开自有网络。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四种标记评论、三种投递模式（草稿/发布/审批收件箱）
- 支持自托管模型：LiteLLM、vLLM、Ollama 等 OpenAI 兼容后端
- 代码级护栏：未标记评论拒发、MR 移动则不发布
- 插件系统（SKILL.md 包与 plugin-sdk 代码插件）与 OIDC/GitLab/GitHub SSO

## 适用场景

- 给自管理 GitLab 的合并请求自动生成代码审查评论
- 团队希望用自托管模型做审查、代码不出内网
- 通过审批收件箱人工筛选和改写 AI 评论后再发布

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3:  Self-hosted AI code review for GitLab merge requests.
> L28: - **Any model.** LiteLLM, vLLM, Ollama, OpenRouter, OpenAI, Azure, Anthropic, Gemini, Bedrock.
> L63: |AI providers|OpenAI-compatible (LiteLLM, vLLM, Ollama, OpenRouter), OpenAI, Azure OpenAI, Anthropic, Google Gemini

## 星数曲线

```mermaid
xychart-beta
    title "ars2062/mergewise 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-24"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-18 4 → 2026-12-24 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `82373fe8969c` · [字段定义](../../DATASET.md)*
