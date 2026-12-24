# ZipengWu365/TOMC

⭐ 265 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/ZipengWu365/TOMC) · [官网](https://github.com/ZipengWu365/TOMC) · 个人维护 · 中文 README

**为 MCP 客户端提供上下文压缩与任务记忆的服务器**

以 MCP server 形式运行的 Python 工具：对手动提供的历史对话与保存的笔记做任务导向的压缩，保留变更事实的最新值及其来源行，支持 prepare_context 与 recall/remember/forget_memory 等接口，记忆存储在本地 ~/.tomc/memory.sqlite3。安装路径覆盖 Claude Code 插件、Codex 安装器、任意 MCP 客户端源码部署与 Python API。README 明确限制：不压缩客户端自身正在进行的会话，短历史收益有限，基于词匹配而非语义，且部分客户端未在真机验证。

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

- 压缩历史时保留变更事实的最新值并附来源行，存疑值标记 STATE?
- MCP server 接入 Claude Code、Codex、Cursor、TRAE、WorkBuddy 等客户端
- 内置离线检查（144 题无模型调用，make reproduce 可复现）
- 支持清华 PyPI 镜像与 uv 镜像应对大陆网络

## 适用场景

- 换新会话时让助手直接读取项目决策的最新版本，无需重复交代背景
- 长历史对话传给模型前压缩输入以减少 token
- 在 Codex 与 Claude Code 之间保留并延续任务记忆

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: ZipengWu365/TOMC MCP server
> L23: 1. **It does not shrink the chat your assistant is already having.** Claude Code and Codex manage their own chat. T
> L67: ```python

## 星数曲线

```mermaid
xychart-beta
    title "ZipengWu365/TOMC 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-05", "2026-12-24"]
    y-axis "stars" 263 --> 266
    line [264, 265, 265]
```

2026-11-25 264 → 2026-12-24 265（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `b4a86fef0f50` · [字段定义](../../DATASET.md)*
