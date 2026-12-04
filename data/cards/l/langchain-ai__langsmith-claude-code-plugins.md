# langchain-ai/langsmith-claude-code-plugins

⭐ 74 · TypeScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/langchain-ai/langsmith-claude-code-plugins) · [官网](https://langchain.com) · 组织维护

**把 Claude Code 会话追踪上传到 LangSmith 的插件**

面向使用 Claude Code 的开发者与团队的追踪插件：开启后把每轮对话、模型调用（模型名、token 计数）、工具与子代理的输入输出上传到 LangSmith 供查看。支持个人与组织两种安装方式，管理员可用受管文件锁定设置（含文件属主与符号链接校验）、选择项目或 agent 工作区、按会话静默隐藏内容。上传前默认剥离密钥；凭据失效时默认仅暂停上传，也可开启 strict_auth 阻断提示。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 记录模型调用、工具/技能调用与嵌套子代理结构
- git 仓库内的文件操作附带仓库名、分支、提交与作者标记
- 上传前默认剥离 API key、JWT、PEM 等密钥模式
- 管理员可通过受管 JSON 文件锁定设置并经 MDM 分发

## 适用场景

- 在 LangSmith 中回看 Claude Code 代理实际执行了什么
- 团队统一开启追踪并将轨迹集中到指定项目/工作区
- 处理敏感会话时静默单条对话，只上传结构不上传内容

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: Sends your Claude Code conversations to LangSmith so you can see what the agent actually did.
> L13: ## Install
> L97: Each model call includes the conversation so far and the reply along with the model name, provider and token counts

## 星数曲线

```mermaid
xychart-beta
    title "langchain-ai/langsmith-claude-code-plugins 星数(近 7 点)"
    x-axis ["2026-11-01", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-14", "2026-11-27", "2026-12-04"]
    y-axis "stars" 71 --> 75
    line [73, 72, 73, 72, 73, 74, 74]
```

2026-11-01 73 → 2026-12-04 74（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `6f6e869508dc` · [字段定义](../../DATASET.md)*
