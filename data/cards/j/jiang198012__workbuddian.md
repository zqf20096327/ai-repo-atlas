# jiang198012/workbuddian

⭐ 83 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/jiang198012/workbuddian) · [官网](https://obsidian.md/plugins?id=workbuddian) · 个人维护 · 中文 README

**Obsidian 插件：把本机 CodeBuddy CLI/Hermes agent 变成 vault 内 AI 聊天**

Obsidian 社区插件，通过 ACP 协议将本机的 CodeBuddy CLI（官方版或 WorkBuddy 桌面端内置版）或 Hermes Agent 接入 Vault：提供流式对话、@ 引用笔记/文件/MCP 服务器、批准卡与三种权限模式、行级 diff 与一键撤销、内联编辑、会话管理与回复写回笔记。仅支持 Windows/macOS 桌面端，需 Obsidian 1.7.2+；Hermes 远程 gateway 走不弹批准卡的轻量模式。面向已在用这些本地 agent 并希望在笔记内协作的用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双后端：CodeBuddy CLI 与 Hermes Agent，均经 ACP 提供工具调用/批准卡/分叉
- @ 引用笔记、文件、子代理、MCP 服务器，选中文字自动作上下文
- 写文件/执行命令前弹批准卡，三种权限模式；行级 diff 与一键撤销
- 自动发现本机 CLI、Hermes 配置与 Node.js 路径

## 适用场景

- 在 Obsidian 笔记旁与本机 AI agent 对话并引用笔记
- 让 agent 编辑 Vault 内文件并逐步批准或一键撤销
- 选中文字让 AI 就地改写
- 用模板做写作、翻译、代码审查并写回笔记

## 场景标签

`编码 Agent` `知识库管理` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L6:  Obsidian plugin
> L12: **Workbuddian** 是一个 Obsidian 社区插件，把你本机的 AI agent 接进 Vault：**Hermes Agent**，或 **CodeBuddy CLI**（也可以直接用 **WorkBuddy**
> L27: |**两种后端**|**CodeBuddy CLI**（官方 CLI，或 WorkBuddy 桌面端内置的 CLI）与 **Hermes Agent**。两者都通过 ACP 运行，工具调用、批准卡、思考过程、上下文用量、会话分叉都

## 星数曲线

```mermaid
xychart-beta
    title "jiang198012/workbuddian 星数(近 9 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-09", "2026-12-16", "2026-12-24"]
    y-axis "stars" 74 --> 84
    line [75, 76, 77, 79, 80, 81, 82, 83, 83]
```

2026-11-25 75 → 2026-12-24 83（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `216003c7bc6f` · [字段定义](../../DATASET.md)*
