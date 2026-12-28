# jiang198012/workbuddian

⭐ 83 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/jiang198012/workbuddian) · [官网](https://obsidian.md/plugins?id=workbuddian) · 个人维护 · 中文 README

**把本机 CodeBuddy/Hermes agent 接入 Obsidian vault 的聊天插件**

Obsidian 社区插件，通过 ACP 协议把本机运行的 AI agent 接进 Vault：支持官方 CodeBuddy CLI 与 Hermes Agent 两种后端，并可实验性接入 Claude Code、Kimi Code、Qwen Code 等智能体。提供流式对话、@ 引用笔记与文件、写文件/执行命令前的批准卡与三种权限模式、行级 diff 与一键撤销、MCP 与子代理管理、会话管理与回复写回笔记。仅支持 Windows/macOS 桌面端，需 Obsidian 1.7.2+，后端依赖用户自行安装的 CLI 与账号。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 ACP 接入 CodeBuddy CLI、Hermes Agent 及 Claude Code/Kimi Code/Qwen Code 等智能体
- 写文件/执行命令前弹批准卡，三种权限模式可切换
- 行级 diff 展示 agent 改动，Vault 内局部编辑可一键撤销
- @ 引用笔记、文件、子代理与 MCP 服务器，支持 @stats Vault 统计

## 适用场景

- 在 Obsidian 笔记旁边直接和本机 agent 对话问答
- 让 agent 按步骤改写笔记，逐条批准并撤销改动
- 可视化管理 MCP 服务器并按会话引用
- 把聊天回复导出或写回为 Markdown 笔记

## 场景标签

`知识库管理` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L12: **Workbuddian** 是一个 Obsidian 社区插件，把你本机的 AI agent 接进 Vault：**Hermes Agent**，或官方 **CodeBuddy CLI**。在笔记旁边对话、用 `@` 引用笔记
> L27: |**两种后端**|官方 **CodeBuddy CLI** 与 **Hermes Agent**。两者都通过 ACP 运行，工具调用、批准卡、思考过程、上下文用量、会话分叉都可用。Hermes 使用远程 gateway，或本机 

## 星数曲线

```mermaid
xychart-beta
    title "jiang198012/workbuddian 星数(近 6 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-03", "2026-12-09", "2026-12-16", "2026-12-28"]
    y-axis "stars" 78 --> 84
    line [79, 80, 81, 82, 83, 83]
```

2026-11-29 79 → 2026-12-28 83（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `6966bcfa8699` · [字段定义](../../DATASET.md)*
