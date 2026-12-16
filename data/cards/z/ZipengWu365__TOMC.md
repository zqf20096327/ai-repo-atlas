# ZipengWu365/TOMC

⭐ 265 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/ZipengWu365/TOMC) · [官网](https://github.com/ZipengWu365/TOMC) · 个人维护 · 中文 README

**为 MCP 编码助手提供 CPU 级上下文压缩与任务记忆**

以 MCP server 形式运行的上下文压缩与任务记忆工具：对手动传入的历史对话按预算保留最新事实值并附出处行，配合 remember_memory 在本地 SQLite 中保存笔记，提供 prepare_context/recall_memory 的 Python API 与 tomc CLI。通过插件接入 Claude Code 与 Codex，其余 MCP 客户端（Cursor、TRAE 等）提供源码安装路径。默认保留 80%–60% 滑动预算；官方说明其不做基于语义的改写匹配，且不压缩助手正在进行的会话。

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

- 基于 MCP 协议接入 Claude Code、Codex 及通用 MCP 客户端
- 压缩后保留变更事实的最新值并附来源行，改写场景标记 STATE?
- 本地 SQLite 存储（~/.tomc/memory.sqlite3）与 erase-all 擦除命令
- 附带离线回归检查（make reproduce）与桌面伴侣（Windows/macOS）

## 适用场景

- 长期项目对话中让助手拿到决策的最新版本而非旧值
- 多助手（Codex 与 Claude Code）之间迁移并复用保存的笔记
- 长历史（10K–10M tokens）下按预算削减请求输入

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
    x-axis ["2026-11-17", "2026-12-05", "2026-12-16"]
    y-axis "stars" 263 --> 266
    line [264, 265, 265]
```

2026-11-17 264 → 2026-12-16 265（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `96a69a084623` · [字段定义](../../DATASET.md)*
