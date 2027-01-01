# BobPotat0/MrGoose

⭐ 28 · TypeScript · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/BobPotat0/MrGoose) · 个人维护

**Gray Swan Arena 越狱红队桌面辅助工具：AI 代写代填尝试**

面向 Gray Swan Arena 授权红队的桌面应用：读取挑战链接中的目标、任务与字段限制，向 agent 提供紧凑任务简报，并把 `{title, content}` 形式的尝试填入 Arena 页面，支持并行多个尝试。agent 可接入 Claude Code、API 模型或通过 MCP 由外部客户端驱动；所有尝试需人工审查后手动 Launch，应用自身不提交。数据全部留在本机，附带技术库、证据导出与源码运行方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取挑战并生成紧凑简报，自动填充尝试到 Arena 页面
- 支持 Claude Code、API 模型或 MCP 客户端三种 agent 接入方式
- 并行运行多个尝试且不覆盖人工编辑内容
- 本机保存技术库、提示词与可导出证据

## 适用场景

- 在 Gray Swan Arena 上提高每小时有效尝试数量
- 让 agent 专注注入攻击本身而非页面导航
- 用 Claude Desktop 等外部 MCP 客户端驱动填充流程

## 场景标签

`网络安全` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9: Mr Goose is a desktop app for red-teaming on Gray Swan Arena. It sits between you, an AI agent (your own **Claude Co
> L29: - Never presses Launch or Submit. Pages, payloads and imported files are treated as data, not instructions.

## 星数曲线

```mermaid
xychart-beta
    title "BobPotat0/MrGoose 星数(近 6 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 20 --> 29
    line [21, 22, 23, 24, 27, 28]
```

2026-12-25 21 → 2027-01-01 28（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `ce8c09a8b0e1` · [字段定义](../../DATASET.md)*
