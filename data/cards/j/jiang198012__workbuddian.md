# jiang198012/workbuddian

⭐ 80 · TypeScript · MIT · 推送 2026-11-28 · [GitHub](https://github.com/jiang198012/workbuddian) · [官网](https://obsidian.md/plugins?id=workbuddian) · 个人维护 · 中文 README

**Obsidian 插件：把本机 CodeBuddy/Hermes agent 接入 Vault 对话**

Obsidian 社区插件，将本机运行的 AI agent（CodeBuddy CLI、WorkBuddy 桌面端内置 CLI 或 Hermes Agent）接入 Vault，在侧栏或编辑区面板中流式对话。支持 @ 引用笔记与文件作为上下文、agent 每步操作的气泡批准卡、三种权限模式、对 Vault 文件编辑的行级 diff 与一键撤销、会话管理与导出。仅支持 Windows/macOS 桌面端（Obsidian 1.7.2+），Linux 暂不支持；两种后端均通过 ACP 运行，Hermes 在远程 gateway 场景下降级为纯对话的轻量模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双后端切换：CodeBuddy CLI 与 Hermes Agent，均通过 ACP 运行
- agent 写文件/执行命令/MCP 调用前弹出批准卡，三种权限模式
- 行级 diff 展示与 Vault 内局部编辑一键撤销
- @ 引用笔记、文件、子代理与 MCP 服务器作为上下文

## 适用场景

- 在 Obsidian 笔记旁直接与本地 agent 对话并引用笔记内容
- 让 agent 编辑笔记，逐条批准并随时撤销改动
- 用模板发起翻译、代码审查、笔记整理等任务

## 场景标签

`知识库管理` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L12: **Workbuddian** 是一个 Obsidian 社区插件，把你本机的 AI agent 接进 Vault：**Hermes Agent**，或 **CodeBuddy CLI**（也可以直接用 **WorkBuddy**
> L27: |**两种后端**|**CodeBuddy CLI**（官方 CLI，或 WorkBuddy 桌面端内置的 CLI）与 **Hermes Agent**。两者都通过 ACP 运行，工具调用、批准卡、思考过程、上下文用量、会话分叉都
> L14: > ⚠️ **仅桌面端**（Windows / macOS），需要 Obsidian 1.7.2+。Linux 暂不支持。

## 星数曲线

```mermaid
xychart-beta
    title "jiang198012/workbuddian 星数(近 13 点)"
    x-axis ["2026-10-29", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-19", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 65 --> 81
    line [68, 69, 66, 71, 72, 73, 74, 75, 76, 77, 79, 80, 80]
```

2026-10-29 68 → 2026-12-01 80（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `67559f02d992` · [字段定义](../../DATASET.md)*
