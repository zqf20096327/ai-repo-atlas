# mkemeter/obsidian-vaultgate-mcp

⭐ 21 · TypeScript · GPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/mkemeter/obsidian-vaultgate-mcp) · 个人维护

**让任意 MCP AI 客户端本地安全访问 Obsidian 笔记库的服务器**

本地运行的 Model Context Protocol 服务器，把 Obsidian 笔记库桥接给支持 MCP 的 AI 客户端（Claude Code、Cursor、Windsurf、Zed 等），基于 Obsidian 内置 CLI API，无需安装插件。所有读写操作委托给运行中的 Obsidian 实例，服务器仅绑定 127.0.0.1。提供全文与离线语义搜索（基于 @huggingface/transformers，本地推理）、任务管理、模板应用、写操作两步预览确认、scope zones 访问边界，以及 VAULTGATE.md 约定文件自动注入 AI 会话。提供 npm headless 包与 macOS Apple Silicon 托盘应用两种发行形式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读写全部委托运行中的 Obsidian 实例，不直接操作库文件，仅绑定 127.0.0.1
- 离线语义搜索基于 @huggingface/transformers，本地推理无网络调用
- 每次写操作先 dry-run 预览再确认；scope zones 在服务器代码层强制访问边界
- VAULTGATE.md 约定文件自动注入每个 AI 会话，支持 {{date}}/{{client}} 等动态变量

## 适用场景

- 用自然语言让 AI 读取、检索、创建和编辑我的 Obsidian 笔记
- 跨全库汇总待办任务并直接写入今日日记
- 在 Claude Code / Cursor 等客户端中把笔记库作为知识来源接入

## 场景标签

`知识库管理` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L14: VaultGate is a local Model Context Protocol server that bridges any MCP-compatible AI client with your Obsidian vau
> L30: Joule Work, Claude, Cursor, Windsurf, Zed, and anything else that speaks MCP — via HTTP or stdio.
> L52: Most vault bridges read and write your `.md` files directly on disk. VaultGate doesn't — every read and write is de

## 星数曲线

```mermaid
xychart-beta
    title "mkemeter/obsidian-vaultgate-mcp 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-12-03", "2026-12-22"]
    y-axis "stars" 19 --> 22
    line [20, 21, 21]
```

2026-11-23 20 → 2026-12-22 21（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `0d56dc64e9d2` · [字段定义](../../DATASET.md)*
