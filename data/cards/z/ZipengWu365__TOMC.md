# ZipengWu365/TOMC

⭐ 265 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/ZipengWu365/TOMC) · [官网](https://github.com/ZipengWu365/TOMC) · 个人维护 · 中文 README

**为 AI 编程助手提供 CPU 上下文压缩与任务记忆的 MCP 服务器**

以 MCP 服务器形式运行的上下文压缩与任务记忆工具：将用户提供的历史对话与保存的笔记压缩后注入模型请求，只保留事实的最新取值并标注来源行，支持 prepare_context/recall_memory/remember_memory 等 Python API。接入方式覆盖 Claude Code 插件、Codex 安装器及通用 MCP 客户端配置写入。限制：不改变助手当前会话自身管理的聊天；约 10K token 以下的短历史收益有限；匹配基于词语而非语义，改写式更新可能遗漏；Cursor/TRAE 等客户端未在真实环境核验。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 任务导向的记忆编译：事实变更后仅返回最新取值并附来源行
- 默认预算下 144 题离线自测全部保留最新值，无需模型调用可复现
- MCP 客户端配置写入前自动备份，支持 Cursor/Claude Desktop/WorkBuddy 等
- 笔记本地存储于 ~/.tomc/memory.sqlite3，可按笔记本或全量擦除

## 适用场景

- 让 AI 编程助手记住项目技术选型的最新决定，避免重新解释项目背景
- 长历史对话送入模型前压缩请求输入
- 在不同助手（Codex 与 Claude Code）间延续同一份任务笔记
- 离线复现上下文压缩的评测结果

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: ZipengWu365/TOMC MCP server
> L23: 1. **It does not shrink the chat your assistant is already having.** Claude Code and Codex manage their own chat. T
> L26: 4. **What gets stored, and how to erase it.** Results of `prepare_context` and `recall_memory` are not saved unless

## 星数曲线

```mermaid
xychart-beta
    title "ZipengWu365/TOMC 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-12-05", "2026-12-22"]
    y-axis "stars" 263 --> 266
    line [264, 265, 265]
```

2026-11-23 264 → 2026-12-22 265（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `eaf60f3419ed` · [字段定义](../../DATASET.md)*
