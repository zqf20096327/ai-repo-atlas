# ZipengWu365/TOMC

⭐ 265 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/ZipengWu365/TOMC) · [官网](https://github.com/ZipengWu365/TOMC) · 个人维护 · 中文 README

**为 MCP 编码助手提供上下文压缩与任务记忆的服务器**

以 MCP server 形式提供的任务型记忆压缩（TOMC）工具：从用户提供的项目历史与笔记中提取变化的键值事实，按预算压缩后交给助手的当前请求，使变更后的事实（如框架迁移的最终选择）能连同出处一起返回。提供 Claude Code 插件、Codex 安装包、通用 MCP 客户端源码安装与 Python API；笔记本地存于 SQLite，含 tomc doctor/try/erase 等命令。作者注明短历史收益有限、词面匹配可能漏改写表述、部分客户端未经真机验证、论文未公开。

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

- prepare_context 将历史压缩为含最新值与出处的消息
- 本地 SQLite 存储笔记，提供 forget_memory 与 erase-all 清除
- 提供离线回归题集与 make reproduce 复现路径
- 默认预算随历史规模从 80% 滑动至 60%，下限 1,024 tokens

## 适用场景

- 多轮框架迁移后让助手拿到最新决策而非旧版本
- 在 Codex 与 Claude Code 之间延续保存的任务笔记
- 长项目历史下降低发送给模型的输入 token

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: ZipengWu365/TOMC MCP server
> L23: 1. **It does not shrink the chat your assistant is already having.** Claude Code and Codex manage their own chat. T
> L54: ### Any MCP client (Cursor, Claude Desktop, WorkBuddy, TRAE …)

## 星数曲线

```mermaid
xychart-beta
    title "ZipengWu365/TOMC 星数(近 4 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-12-05"]
    y-axis "stars" 198 --> 271
    line [264, 204, 264, 265]
```

2026-11-02 264 → 2026-12-05 265（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `7b2dcefd3e5d` · [字段定义](../../DATASET.md)*
