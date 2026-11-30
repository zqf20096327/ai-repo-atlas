# talirezun/the-curator

⭐ 108 · JavaScript · NOASSERTION · 推送 2026-11-29 · [GitHub](https://github.com/talirezun/the-curator) · 个人维护

**本地知识库引擎：把阅读积累成 wiki，供团队与 agent 跨会话复用**

一个本地优先的桌面应用（Windows/macOS 安装包，Linux 以本地服务器在浏览器打开），把用户读入的 PDF、Markdown 和文本整理成互相链接的 markdown wiki，页面随新来源更新而非复制；知识分三层——个人 wiki、可选的团队 Shared Brain、以及供编码 agent 通过 MCP 或 my-curator 命令读写的工作状态与基础文档。数据以纯 markdown 存于用户自己的 GitHub 私有仓库，可用 Obsidian 打开；需要配置 AI 厂商 API key（如 Google Gemini 免费档）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 新来源更新既有 wiki 页面而非新增副本，知识持续累积
- 通过 MCP stdio 子进程向 Claude Desktop、Claude Code、Cursor 等 MCP 客户端提供项目上下文
- 三类上下文分治：知识累积、状态被取代、基础文档整篇替换
- my-curator 命令行支持离线读取/保存交接状态与安装 hooks

## 适用场景

- 把长期阅读整理成个人 wiki 并用 Obsidian 浏览
- 团队共建共享知识库
- 让编码 agent 在跨会话、换模型或换机器后恢复工作状态

## 场景标签

`Agent 记忆` `知识库管理` · 领域:Agent 开发

## 证据(README 行号)

> L108: before it can start — the state and the canonical documents — arrive in a single MCP call.
> L132: local MCP client — an AI assistant allowed to launch a small helper program on your machine, like
> L133: Claude Desktop, Claude Code or Cursor — reads and writes them.

## 星数曲线

```mermaid
xychart-beta
    title "talirezun/the-curator 星数(近 9 点)"
    x-axis ["2026-10-28", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-19", "2026-11-20", "2026-11-26", "2026-11-29", "2026-11-30"]
    y-axis "stars" 99 --> 109
    line [101, 102, 100, 103, 104, 105, 107, 108, 108]
```

2026-10-28 101 → 2026-11-30 108（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `ce36018b531f` · [字段定义](../../DATASET.md)*
