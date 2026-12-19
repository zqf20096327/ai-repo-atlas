# langchain-ai/langsmith-claude-code-plugins

⭐ 74 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/langchain-ai/langsmith-claude-code-plugins) · [官网](https://langchain.com) · 组织维护

**将 Claude Code 会话追踪上报到 LangSmith 的插件**

面向 Claude Code 的 LangSmith 追踪插件：把对话、模型调用（含模型名、token 计数）、工具调用输入输出、子代理嵌套结构上传至 LangSmith 供查看。支持个人安装与企业批量部署（managed 文件锁定设置、MDM 分发）、多种凭证方式（CLI 登录/API key）、密钥自动脱敏、单会话静音、strict auth 模式，并提供故障排查与设置表。追踪默认关闭，需在配置文件中开启；凭证失效时暂停上传但不阻断提示词。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 记录每次模型调用的对话、模型名、provider 与 token 计数，工具调用含输入输出
- git 仓库内的文件操作标记仓库名、分支、commit 与作者
- 上传前剥离 API key、JWT、PEM 等密钥模式，支持自定义脱敏规则
- 企业级 managed 文件锁定设置，支持 workspace/project 归集追踪

## 适用场景

- 查看 Claude Code agent 实际执行了哪些步骤和工具调用
- 团队统一配置追踪目标项目并锁定成员设置
- 在敏感对话中静音追踪，避免内容上传

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L1: # LangSmith Tracing for Claude Code
> L3: Sends your Claude Code conversations to LangSmith so you can see what the agent actually did.
> L97: Each model call includes the conversation so far and the reply along with the model name, provider and token counts

## 星数曲线

```mermaid
xychart-beta
    title "langchain-ai/langsmith-claude-code-plugins 星数(近 3 点)"
    x-axis ["2026-11-20", "2026-11-27", "2026-12-19"]
    y-axis "stars" 72 --> 75
    line [73, 74, 74]
```

2026-11-20 73 → 2026-12-19 74（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `340c73593c5f` · [字段定义](../../DATASET.md)*
