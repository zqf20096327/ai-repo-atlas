# derailed-dash/gemini-review-action

⭐ 21 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/derailed-dash/gemini-review-action) · [官网](https://github.com/derailed-dash/gemini-review-action) · 个人维护

**以 GitHub Action 运行的 Gemini PR 审查与 Issue 自动分诊工具**

一个可安装为 GitHub Action 的自动化工具，使用 Google Gemini 模型对 Pull Request 执行逐行代码审查，并对新增 Issue 动态打标签与分诊。工作流包括扫描 PR diff、按代码库规模选择全量或稀疏上下文注入、利用 Gemini 上下文缓存与多轮复用降低成本、通过结构化 JSON 输出生成审查意见，并以 GitHub suggestion 块形式提交可一键应用的修改建议。支持 Gemini API Key 或 Vertex AI WIF 认证，可通过 TOML 配置自定义提示词与角色风格。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 逐行 PR 审查与基于文本、评论及截图的 Issue 自动分诊
- 混合代码库上下文：小库全量加载、大库按文件树与关键文件稀疏注入
- Gemini 上下文缓存与跨 PR 缓存复用机制降低 token 成本
- 支持 MCP 查询 Google 开发者文档与 .agents/skills 按需加载项目规范

## 适用场景

- 在 CI/CD 流水线中对每个 PR 自动执行代码审查
- 为新提交的 Issue 自动打标签、排优先级
- 通过 /gemini-review 评论按需触发审查

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L9: **Automated, Google Gemini-based Pull Request reviews and Issue Triaging for all your GitHub repositories and CI/CD 
> L21: - **AI-Powered Code Reviews**: Automated, constructive line-specific feedback on Pull Requests using Google Gemini 
> L22: - **Automated Issue Triage**: Dynamically labels, prioritises, and triages incoming issues using text descriptions,

## 星数曲线

```mermaid
xychart-beta
    title "derailed-dash/gemini-review-action 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-11-27 21 → 2026-12-26 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `6d3514da99a5` · [字段定义](../../DATASET.md)*
