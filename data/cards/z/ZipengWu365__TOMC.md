# ZipengWu365/TOMC

⭐ 265 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/ZipengWu365/TOMC) · [官网](https://github.com/ZipengWu365/TOMC) · 个人维护 · 中文 README

**为 Codex/Claude Code 等 MCP 客户端提供上下文压缩与任务记忆**

以 MCP server 形式运行的上下文压缩与任务记忆工具：对用户交给它的历史记录做任务导向压缩，保留变更事实的最新值并附来源行，变更可疑处标记 STATE? 供人工核验；记忆以 SQLite 存于本地，可按条或全部删除。支持 Claude Code 插件、Codex 安装包、任意 MCP 客户端源码安装及 Python API 四种路径。README 声明其不压缩助手当前会话、短历史收益有限、依赖词面匹配，且 Cursor/TRAE/WorkBuddy 的工具调用未经真机验证。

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

- prepare_context 压缩历史并保留变更事实最新值与来源行
- 记忆以 ~/.tomc/memory.sqlite3 本地存储，提供 forget_memory 与 tomc erase-all 删除命令
- 支持 Claude Code 插件、Codex zip 安装、任意 MCP 客户端源码安装与 Python API
- 内置 144 题离线检查（make reproduce 可复现）与桌面伴侣（Windows/macOS）

## 适用场景

- 让 AI 编程助手在长项目历史中拿到决策的最新值而不是旧版本
- 在 Codex、Claude Code 等客户端间切换时保留任务笔记
- 长对话场景下按预算压缩发送给模型的历史以减少输入

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: ZipengWu365/TOMC MCP server
> L23: 1. **It does not shrink the chat your assistant is already having.** Claude Code and Codex manage their own chat. T
> L71: response = client.chat.completions.create(model=model, messages=prepared.messages)

## 星数曲线

```mermaid
xychart-beta
    title "ZipengWu365/TOMC 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-05", "2026-12-31"]
    y-axis "stars" 263 --> 266
    line [264, 265, 265]
```

2026-12-02 264 → 2026-12-31 265（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `a7067d68c405` · [字段定义](../../DATASET.md)*
