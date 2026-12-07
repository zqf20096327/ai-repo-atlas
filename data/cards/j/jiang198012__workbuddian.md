# jiang198012/workbuddian

⭐ 81 · TypeScript · MIT · 推送 2026-12-02 · [GitHub](https://github.com/jiang198012/workbuddian) · [官网](https://obsidian.md/plugins?id=workbuddian) · 个人维护 · 中文 README

**Obsidian 插件：在 vault 内接入本地 CodeBuddy CLI 或 Hermes agent 聊天**

Obsidian 社区插件，把本机运行的 AI agent（CodeBuddy CLI、WorkBuddy 桌面端内置 CLI 或 Hermes Agent）接入 vault，在侧栏或主编辑区提供流式聊天面板。支持 `@` 引用笔记与文件作为上下文、`/` 命令与 Skills 补全、MCP 服务器可视化管理、子代理 JSON 定义；工具调用前在气泡中弹批准卡，三种权限模式可切换；文件改动以行级 diff 展示并可一键撤销；提供会话管理、模板常驻指令、回复写回笔记等能力。仅支持 Windows/macOS 桌面端，需 Obsidian 1.7.2+。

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

- 双后端设计：CodeBuddy CLI 与 Hermes Agent 均通过 ACP 运行
- 批准卡与三种权限模式（每步询问/计划模式/完全访问）
- 行级 diff 展示 agent 文件改动，vault 内局部编辑一键撤销
- `@` 引用笔记/文件/子代理/MCP 服务器，选中文字自动作为上下文

## 适用场景

- 在 Obsidian 笔记旁直接与本地 AI agent 对话
- 让 agent 修改笔记并用 diff 审查、撤销改动
- 通过模板做翻译、代码审查、笔记整理等任务

## 场景标签

`编码 Agent` `知识库管理` · 领域:编码与开发

## 证据(README 行号)

> L12: **Workbuddian** 是一个 Obsidian 社区插件，把你本机的 AI agent 接进 Vault：**Hermes Agent**，或 **CodeBuddy CLI**（也可以直接用 **WorkBuddy**
> L27: |**两种后端**|**CodeBuddy CLI**（官方 CLI，或 WorkBuddy 桌面端内置的 CLI）与 **Hermes Agent**。两者都通过 ACP 运行，工具调用、批准卡、思考过程、上下文用量、会话分叉都

## 星数曲线

```mermaid
xychart-beta
    title "jiang198012/workbuddian 星数(近 12 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-19", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-07"]
    y-axis "stars" 65 --> 82
    line [66, 71, 72, 73, 74, 75, 76, 77, 79, 80, 81, 81]
```

2026-11-07 66 → 2026-12-07 81（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `a824ed7beb9b` · [字段定义](../../DATASET.md)*
