# Primex-tech-labs/codepilot

⭐ 30 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/Primex-tech-labs/codepilot) · 组织维护

**面向开发者的 AI 代码智能平台：仓库分析、代码审查与工作区**

基于 Flask 的开发者平台，分阶段实现：用户认证与 PostgreSQL 持久化、AI 聊天（SSE 流式）与代码生成/解释/重构工具、GitHub OAuth 集成与仓库/提交/Issue/PR 浏览、工作区项目导入与全项目 AI 分析、PR 与项目级 AI 代码审查（[CONFIRMED]/[SUGGESTION] 结构化发现）、团队协作与插件扩展，另含只读 Stellar/Soroban 检查工具与恶意代码启发式扫描。LLM 层提供者无关，默认离线 mock，可配置 OpenAI 兼容端点，用户自带 API key（AES-256-GCM 加密存储）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- AI 代码审查输出结构化发现（severity/category/confidence/位置）并区分确认与推断
- 仓库内容在提示中标记为不可信 DATA 以抵抗提示注入
- GitHub token 与 LLM API key 均加密存储，上下文有字符数上限
- 默认离线 mock provider，可切换 OpenAI 兼容客户端

## 适用场景

- 连接 GitHub 后对 PR 与项目运行 AI 代码审查
- 导入代码库并进行架构、缺陷、测试覆盖等 AI 分析
- 用自然语言生成代码或起草提交信息
- 检查 Stellar/Soroban 合约与账户信息

## 场景标签

`代码审查` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L16: CodePilot is a modern, developer-first AI code intelligence platform: GitHub-aware
> L122: - **AI code generation** — generate code from natural language, plus code
> L129: - **Provider abstraction** — a provider-agnostic LLM service layer with an

## 星数曲线

```mermaid
xychart-beta
    title "Primex-tech-labs/codepilot 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-10", "2026-12-11"]
    y-axis "stars" 13 --> 31
    line [14, 29, 30, 30]
```

2026-12-02 14 → 2026-12-11 30（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `93a2203a07af` · [字段定义](../../DATASET.md)*
