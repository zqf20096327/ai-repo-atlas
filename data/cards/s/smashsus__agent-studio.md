# smashsus/agent-studio

⭐ 3 · Kotlin · 推送 2026-12-06 · [GitHub](https://github.com/smashsus/agent-studio) · 个人维护

**安卓端 AI agent 工作区：接入自定义模型端点执行多步任务**

面向 Android 的 provider-neutral AI agent 与聊天工作区，用户自带 OpenAI 兼容端点或 Web 会话。默认 Raw Chat 模式，可切换 Agent Tools 模式调用 31 个内置工具与外部 MCP 工具进行多步执行；提供本地 Markdown 知识库（SQLite FTS5 索引）、SKILL.md 技能模块、GitHub 仓库浏览与推拉、Swarm 多 agent 协作、Room 长期记忆，凭据加密存储于 Android Keystore。通过 GitHub Releases 分发 APK，无需源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 31 个内置工具加 MCP 外部工具的多步 agent 执行，三档自治策略（Autonomous/Balanced/Strict）
- 本地 Markdown 上下文库与 FTS5 全文索引，发送前逐条审阅注入摘录
- SKILL.md 模块化技能系统，支持导入/导出/触发词自动匹配
- GitHub PAT/OAuth 接入，浏览仓库并直接 push/commit/开 PR

## 适用场景

- 在手机上用自有 API 端点跑多步 agent 工作流
- 让 agent 操作本机工具并保留可审计的记忆库
- 通过对话浏览 GitHub 仓库并提交代码变更

## 场景标签

`Agent 记忆` `多智能体` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L5: A provider-neutral AI agent and chat workspace for Android. Connect any OpenAI-compatible model or web session, stag
> L22: Most mobile AI apps stop at a basic chat screen. **Agent Studio** gives you clean **Raw Chat** by default alongside

## 星数曲线

```mermaid
xychart-beta
    title "smashsus/agent-studio 星数(近 2 点)"
    x-axis ["2026-12-07", "2026-12-10"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-07 3 → 2026-12-10 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `e2198f3dd884` · [字段定义](../../DATASET.md)*
