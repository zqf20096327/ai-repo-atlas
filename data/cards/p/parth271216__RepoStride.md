# parth271216/RepoStride

⭐ 4 · JavaScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/parth271216/RepoStride) · 个人维护

**为 AI 编码 agent 提供跨会话可复用的本地工作流记忆**

以 npm CLI 分发的编码 agent 记忆工具：从本地 Git 与 Claude Code/Codex 会话日志中索引成功的工作流（编辑文件与通过的测试），需两次独立会话一致才标记为已验证，之后在匹配任务出现时向 agent 提供短提示（约 15 tokens），减少重复搜索仓库的开销。索引与匹配在本地运行，不需 API key 或模型调用；通过 hooks 自动学习与召回，或经 MCP/DeepSeek Harness 插件按需召回。当前为 beta，需 Node.js 20+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 跨会话/跨 agent（Claude Code↔Codex）复用已验证工作流，经 .repostride/ 共享
- 两次独立成功会话才确认工作流，文件变更或冲突证据会抑制提示
- 本地索引与匹配不消耗模型 tokens，无需 API key
- 支持 MCP 客户端按需请求工作流与计划

## 适用场景

- 减少 agent 在同一仓库中重复搜索文件与测试命令的 token 开销
- 在新会话中快速定位此前修改过的文件与对应测试
- 团队在同一 checkout 内共享本地工作流记忆

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: # Reduce repeated searches. Give your coding agent memory.
> L66: |Claude Code|Run `npm install -g repostride`, then `repostride init --agent claude` in your project.|Automatic with
> L110: Claude Code and Codex have built-in integrations. Other local stdio MCP clients can request workflows and plans. M

## 星数曲线

```mermaid
xychart-beta
    title "parth271216/RepoStride 星数(近 3 点)"
    x-axis ["2026-12-24", "2026-12-27", "2026-12-30"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-24 3 → 2026-12-30 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `d86c847a8183` · [字段定义](../../DATASET.md)*
