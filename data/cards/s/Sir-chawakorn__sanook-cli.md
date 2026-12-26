# Sir-chawakorn/sanook-cli

⭐ 10 · TypeScript · Apache-2.0 · 推送 2026-06-22 · [GitHub](https://github.com/Sir-chawakorn/sanook-cli) · [官网](https://www.npmjs.com/package/sanook-cli) · 个人维护

**BYOK 终端 AI 编码 agent，带跨会话持久记忆**

TypeScript 编写的终端编码 agent：prompt→LLM→工具调用循环，提供文件读写/编辑/grep/bash 等工具并经权限层与 OS 沙箱（Seatbelt/bubblewrap）约束，每轮前做 shadow-git 快照支持 /rewind。核心机制是分层持久记忆：Obsidian vault 存 worklog、session note、persona、项目笔记，`~/.sanook/` 存 auto-memory、session JSON 与 BM25 检索索引，每次运行开始注入。BYOK 设计要求用户自备各 provider 的 API key。要求 Node.js ≥22，跨平台提供 npm/curl 脚本/Homebrew 等安装方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨会话结构化记忆：Obsidian vault + 本地索引，会话启动时注入上下文
- OS 沙箱（Seatbelt/bubblewrap）+ 权限审批层 + shadow-git 检查点/回滚
- BYOK 多 provider 接入，支持 Ollama/LM Studio 本地模型
- 本地 gateway、cron、聊天通道与 MCP（stdio+远程 HTTP）

## 适用场景

- 在终端里让 AI 读取/修改代码并执行命令修复测试
- 跨多天项目让 agent 记住此前的决策与上下文
- 用自有 API key 接多个模型服务商，含本地模型
- 通过 gateway/cron 长时间运行 agent 任务

## 场景标签

`编码 Agent` `知识库管理` · 领域:编码与开发

## 证据(README 行号)

> L3:  The terminal AI coding agent with a memory that outlives the session.
> L140: prompt → LLM → tool call → result → loop → answer
> L143: Wrapped in the things real work needs: a permission gate, **structured memory across sessions**, a long-running ga

## 星数曲线

```mermaid
xychart-beta
    title "Sir-chawakorn/sanook-cli 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-26"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-20 10 → 2026-12-26 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `0ff556369db8` · [字段定义](../../DATASET.md)*
